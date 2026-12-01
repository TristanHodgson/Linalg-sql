# When Is It Faster to Multiply Matrices Inside PostgreSQL?

## How this started

This project began as a curiosity rather than a performance question. SQL is Turing complete, so in principle it can compute anything. I wanted to see what that looks like for something concrete, so I tried matrix multiplication.

The obvious way to put a matrix in a table is one row per entry: `(i, j, value)`. Matrix multiplication then turns out to be a single `JOIN` followed by a `GROUP BY` (see [§2](#2-matrix-multiplication-in-sql)). This representation has a useful side effect: a zero entry can simply be left out of the table, and then the join never touches it. Without setting out to, I had reinvented the **coordinate (COO) sparse-matrix format**, one of the standard ways numerical libraries store sparse matrices, and with it the reason the format exists. If most entries are zero, storing and multiplying only the non-zeros saves most of the work.

That raised a practical question. NumPy is far faster per operation, but it stores every entry, zeros included. **How sparse does a matrix have to be before the sparse SQL approach beats dense NumPy, and how does the answer change when the data has to cross a network?**

## What I did

- **SQL implementation:** I wrote the multiplication as a PL/pgSQL function over COO tables.
- **Cost model:** I modelled the cost of the dense client-side workflow (Python + NumPy) and of the sparse in-database workflow (SQL), and derived a **critical density** $d_{\text{crit}}$. Below it, the in-database workflow wins.
- **Benchmarks:** I measured both workflows across matrix size, sparsity and network bandwidth, fitted the model's constants, and tested its predictions.

### Key results

- **The advantage comes from the sparse representation, not from SQL being fast.** SQL work scales as $d^2 n^3$ (only non-zero pairs are multiplied), while dense NumPy does $n^3$ work whatever the density. Per operation, SQL is **about 10.6× slower** ($\gamma / \alpha \approx 10.6$). It wins only once sparsity has removed more than 90% of the multiplications.
- **SQL wins when matrices are sparse enough.** On a local connection the crossover is at density $d_{\text{crit}} \approx 0.31$ (95% CI 0.28–0.33). Below roughly 31% non-zero entries, multiplying inside Postgres is faster.
- **Slower networks favour SQL.** Over a 10 Mbps link, the crossover rises to $d_{\text{crit}} \approx 0.39$ at $n = 700$ and $\approx 0.48$ at $n = 300$, because the client-side workflow has to move data that the in-database workflow never moves.
- **The asymptotic model predicts the measured timings.** At $n = 700$ the model predicts the gap between the two workflows to within about a second at densities 0.1, 0.4 and 0.5, and to within 1% for dense matrices (−146 s predicted vs. ≈ −147 s measured).

So this is really a comparison of **sparse vs. dense** matrix multiplication, carried out in two different environments. The result is the standard argument for sparse formats, measured end to end on a database workflow.

---

## Contents

| Path | What it is |
|------|------------|
| [sql/create.sql](sql/create.sql) | Creates a sample 3×3 matrix table `A` in coordinate format |
| [sql/multiply.sql](sql/multiply.sql) | Defines `mat_mul(a, b, c)`, which multiplies tables `a` and `b` into a new table `c` |
| [benchmark.ipynb](benchmark.ipynb) | Generates random sparse matrices, times both workflows, fits the cost model and draws the plots |
| [graphs/](graphs/) | Figures produced by the notebook |

---

## 1. Storing matrices in a database

Each matrix is a table of `(i, j, value)` triples (*coordinate* or *COO* format):

```sql
CREATE TABLE A (
    i     INT              NOT NULL,
    j     INT              NOT NULL,
    value DOUBLE PRECISION NOT NULL,
    PRIMARY KEY (i, j)
);
```

Entries that are not stored are treated as zero, so a sparse matrix takes space in proportion to its non-zero entries, not to $n^2$.

## 2. Matrix multiplication in SQL

Matrix multiplication $C_{ij} = \sum_k A_{ik} B_{kj}$ maps directly onto a join and an aggregate. Joining `A.j = B.i` pairs every $A_{ik}$ with every $B_{kj}$, and `GROUP BY (i, j)` sums the products:

```sql
CREATE TABLE C AS
SELECT A.i, B.j, SUM(A.value * B.value) AS value
FROM A JOIN B ON A.j = B.i
WHERE A.value != 0 AND B.value != 0
GROUP BY A.i, B.j;
```

[`mat_mul`](sql/multiply.sql) wraps this in a PL/pgSQL function that takes table names. It also adds an index on `A(j)` to speed up the join and a primary key on the result.

### Why sparsity matters here

The join only produces rows where both $A_{ik}$ and $B_{kj}$ are stored. If each entry is non-zero with independent probability $d$, then:

- $A$ and $B$ each hold about $d n^2$ rows.
- For a given $k$, there are about $dn$ stored entries $A_{ik}$ and $dn$ stored entries $B_{kj}$. The join pairs them all, giving $d^2 n^2$ products.
- Summed over all $n$ values of $k$, that is **$d^2 n^3$ multiply-adds**, compared with $n^3$ for a dense product.

At $d = 0.1$ the join does about 1% of the dense work, because zeros are never stored and so never multiplied. This is the reason sparse formats such as COO and CSR exist. The SQL table schema happens to be one of them.

## 3. The two workflows compared

The two workflows differ in representation as well as in where the computation runs:

| | Client-side (Python + NumPy) | In-database (SQL) |
|---|---|---|
| **Representation during multiplication** | **Dense** `ndarray`: all $n^2$ entries, zeros included | **Sparse** COO table: non-zeros only |
| **Multiply-adds** | $n^3$, whatever the density | $\approx d^2 n^3$ |
| **Steps** | Fetch both matrices from Postgres → fill dense arrays → `np.dot` → write the product back | `SELECT mat_mul('mat1', 'mat2', 'mat3_sql')` |

Both workflows start and finish with the data in Postgres, so the comparison is end to end. Every run asserts that both workflows produce the same product (`np.isclose`).

I deliberately compared against dense NumPy because the typical workflow is to pull data into Python and reach for NumPy. A sparse Python library such as `scipy.sparse` would also take advantage of sparsity, and would almost certainly beat SQL per operation. In that case the remaining question is only whether moving the data is worth it (see [Limitations](#7-limitations)).

## 4. Cost model

**Client-side:**

```math
t_{\text{Py}} \approx \alpha n^3 + \beta n^2
```

- $\alpha n^3$ is the measured cost of the whole client-side pipeline (fetch, multiply, write back), which grew close to $n^3$ in practice. NumPy's matrix product takes only milliseconds at these sizes, so most of $\alpha$ is the round-trip through the database driver, not floating-point work.
- $\beta n^2$ is the time to send $n^2$ entries over a network link. With 192 bits per `(i, j, value)` entry and bandwidth $B$, $\beta = 192 / B$. For 10 Mbps, $\beta = 1.92 \times 10^{-5}$ s.

**In-database:**

```math
t_{\text{SQL}} \approx \gamma \, d^2 n^3
```

The data never leaves the server, so there is no network term.

**Critical density.** Setting $t_{\text{SQL}} < t_{\text{Py}}$ and solving for $d$:

```math
\gamma d^2 n^3 < \alpha n^3 + \beta n^2
\quad\Longleftrightarrow\quad
d < d_{\text{crit}} = \sqrt{\frac{\alpha + \beta / n}{\gamma}}
```

Two consequences follow:
- With no network cost ($\beta = 0$), $d_{\text{crit}} = \sqrt{\alpha/\gamma}$, which does not depend on matrix size.
- With a network cost, $d_{\text{crit}}$ rises as $n$ falls, because data transfer becomes a larger share of the client-side cost. For this setup $d_{\text{crit}} \ge 1$ when $n \lesssim 45$, so at those sizes SQL wins at every density.

## 5. Experimental setup

- **Matrices:** entries drawn i.i.d. from $U[0, 1)$ and kept with probability $d$ (Bernoulli mask). Only non-zero entries are stored.
- **Grid:** $n \in \{100, 300, 500, 700\}$ (square $n \times n$ by $n \times n$ multiplications), $d \in \{0.1, 0.3, 0.4, 0.5, 1.0\}$, 3 runs per configuration. Each run generates a fresh 700×700 pair per density, and the smaller sizes are its top-left sub-matrices, so all sizes in a run share the same data.
- **Environment:** PostgreSQL on `localhost` (`work_mem = 2GB`), accessed from Python through SQLAlchemy and psycopg2. Both workflows are timed with `time.time()`.
- **Bandwidth:** the 10 Mbps case is simulated analytically. The modelled transfer time $\beta n^2$ is added to the measured client-side time; the network itself was not throttled.
- **Fitting:** for each of the 20 $(d, n)$ cells I averaged the 3 runs. Then I fitted $\alpha$ from $t_{\text{Py}} = \alpha n^3$ and $\gamma$ from $t_{\text{SQL}} = \gamma d^2 n^3$, each by least squares through the origin, and report standard errors and 95% intervals ($\pm 1.96$ SE).

## 6. Results

### Fitted constants

| Constant | Estimate | Std. error | 95% CI |
|---|---|---|---|
| $\alpha$ (client-side, per $n^3$) | $4.44 \times 10^{-8}$ s | $2.39 \times 10^{-9}$ (5.4%) | $[3.97, 4.91] \times 10^{-8}$ |
| $\gamma$ (SQL, per $d^2 n^3$) | $4.70 \times 10^{-7}$ s | $1.27 \times 10^{-8}$ (2.7%) | $[4.45, 4.95] \times 10^{-7}$ |

![Estimating alpha](graphs/alpha.png)
*Client-side time against $n^3$ (left) and residuals from the fitted line (right). Time does not fall as density falls: at $n = 700$ the $d = 0.1$ runs take about 18 s, close to the 19 s of the fully dense runs, because the dense workflow cannot benefit from zeros.*

![Estimating gamma](graphs/gamma.png)
*SQL time against $d^2 n^3$ (left) and residuals (right). Points from all densities fall on one line, which supports the $d^2 n^3$ scaling.*

### Critical density

$d_{\text{crit}} = \sqrt{(\alpha + \beta/n)/\gamma}$, with the 95% range taken from the extremes of the $\alpha$ and $\gamma$ intervals:

| Matrix size $n$ | Local ($\beta = 0$) | 10 Mbps link |
|---|---|---|
| 100 | 0.31 (0.28–0.33) | 0.71 (0.68–0.74) |
| 300 | 0.31 (0.28–0.33) | 0.48 (0.46–0.50) |
| 500 | 0.31 (0.28–0.33) | 0.42 (0.40–0.44) |
| 700 | 0.31 (0.28–0.33) | 0.39 (0.37–0.41) |
| 1000 | 0.31 (0.28–0.33) | 0.37 (0.35–0.39) |
| 10000 | 0.31 (0.28–0.33) | 0.31 (0.29–0.34) |

As $n \to \infty$, the network term $\beta/n$ vanishes and both columns converge to $\sqrt{\alpha/\gamma}$.

### Model vs. measurement at $n = 700$

Time saved by using SQL, $\Delta t = t_{\text{Py}} - t_{\text{SQL}}$ (positive means SQL is faster):

| Density $d$ | Predicted $\Delta t$ (local) | Measured $\Delta t$ (local)* | Predicted $\Delta t$ (10 Mbps) |
|---|---|---|---|
| 1.0 | −146.0 s | ≈ −147 s | −136.6 s |
| 0.5 | −25.1 s | ≈ −24 s | −15.7 s |
| 0.4 | −10.6 s | ≈ −10.8 s | −1.2 s |
| 0.3 | +0.7 s | ≈ −8.5 s | +10.1 s |
| 0.1 | +13.6 s | ≈ +13.5 s | +23.0 s |

\* Read from the notebook's figures, averaged over 3 runs.

The model gets the sign right in every case except $d = 0.3$, which is right at the predicted local boundary (0.31). There the SQL runs came out slower than the fit, giving the largest residual in the $\gamma$ plot. Near $d_{\text{crit}}$ the two workflows are within noise of each other, so the measured winner there is not reliable.

## 7. Limitations

- **This is sparse vs. dense, not SQL vs. Python.** Most of SQL's advantage comes from storing and multiplying only the non-zeros. A fairer test of SQL as a compute engine would compare against `scipy.sparse`, with the same sparsity advantage on both sides. I expect `scipy.sparse` to win on compute, which would leave data movement ($\beta$) as SQL's only advantage.
- **Synthetic data only.** Uniformly random sparsity matches the independence assumption behind $d^2 n^3$. Real-world matrices, such as power-law graphs, have structured sparsity that would change the join cost.
- **Bandwidth is modelled, not measured.** The 10 Mbps results add $\beta n^2$ to local timings rather than running over a throttled link. $\beta$ also assumes $n^2$ entries are transferred, which is a simplification.
- **One machine, moderate sizes.** All runs used a single local Postgres instance with $n \le 700$. The constants $\alpha$ and $\gamma$ depend on the hardware and configuration; the form of $d_{\text{crit}}$ should carry over.
- **Performance only.** Numerical accuracy and iterative algorithms (e.g. PageRank) are out of scope.

## 8. Reproducing the results

**Requirements:** PostgreSQL, Python 3 and the packages in [requirements.txt](requirements.txt).

1. Create the database and load the function:

   ```bash
   createdb linalg
   psql -U postgres -d linalg -f sql/create.sql
   psql -U postgres -d linalg -f sql/multiply.sql
   ```

2. Install the Python dependencies:

   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the repository root with your connection string:

   ```
   DATABASE_URL=postgresql://<user>:<password>@localhost:5432/linalg
   ```

4. Run [benchmark.ipynb](benchmark.ipynb) top to bottom. The full benchmark takes about 20–25 minutes. It prints the fitted $\alpha$ and $\gamma$ with confidence intervals and writes the figures to `graphs/`. To model a different network speed, change `INTERNET_SPEED` (in Mbps) at the top.

Your constants will differ with your hardware, but $\gamma/\alpha$, and therefore $d_{\text{crit}}$, should land in the same range.

## References

- G. H. Golub & C. F. Van Loan, *Matrix Computations*, 4th ed., 2013. The classical $O(n^3)$ framing.
- T. A. Davis, *Direct Methods for Sparse Linear Systems*, SIAM, 2006. Sparse formats, including coordinate (triplet) storage.
- A. Buluç & J. R. Gilbert, "Parallel Sparse Matrix-Matrix Multiplication and Indexing", *SIAM J. Sci. Comput.* 34(4), 2012.
- J.-W. Hong & H. T. Kung, "I/O complexity: The red-blue pebble game", STOC 1981. Data movement as a first-class cost.
- G. Ballard, *Avoiding Communication in Dense Linear Algebra*, PhD thesis, UC Berkeley, 2013.
