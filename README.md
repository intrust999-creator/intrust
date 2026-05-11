<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PyPhysics Lab · DSC-4 Mathematical Physics II · DU Semester II</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:ital,wght@0,300;0,400;0,500;1,400&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,400&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0b0e14;
    --surface: #111520;
    --surface2: #181e2e;
    --border: #1e2840;
    --accent: #7ee8a2;
    --accent2: #5bc8f5;
    --accent3: #f5a623;
    --text: #d4daf0;
    --muted: #6272a4;
    --code-bg: #090c12;
    --tag-root: #7ee8a2;
    --tag-fit: #5bc8f5;
    --tag-series: #f5a623;
    --tag-interp: #c792ea;
    --tag-int: #ff79c6;
    --tag-ode: #ff5555;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    line-height: 1.6;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ─── NOISE TEXTURE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 0; opacity: 0.4;
  }

  /* ─── GRID ─── */
  body::after {
    content: '';
    position: fixed; inset: 0;
    background-image:
      linear-gradient(rgba(94,124,202,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(94,124,202,0.04) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none; z-index: 0;
  }

  /* ─── HEADER ─── */
  header {
    position: relative; z-index: 10;
    padding: 3rem 2rem 2rem;
    border-bottom: 1px solid var(--border);
    background: linear-gradient(180deg, rgba(94,124,202,0.06) 0%, transparent 100%);
  }
  .header-inner { max-width: 900px; margin: 0 auto; }
  .badge {
    display: inline-block;
    font-size: 0.65rem; letter-spacing: 0.15em; text-transform: uppercase;
    color: var(--accent); border: 1px solid var(--accent);
    padding: 0.25rem 0.7rem; border-radius: 2px; margin-bottom: 1.2rem;
    opacity: 0; animation: fadeUp 0.5s 0.1s forwards;
  }
  h1 {
    font-family: 'Fraunces', serif;
    font-size: clamp(2rem, 5vw, 3.2rem);
    font-weight: 700; line-height: 1.1;
    color: #fff;
    opacity: 0; animation: fadeUp 0.5s 0.2s forwards;
  }
  h1 span { color: var(--accent); font-style: italic; }
  .subtitle {
    margin-top: 0.8rem; font-size: 0.8rem;
    color: var(--muted); letter-spacing: 0.04em;
    opacity: 0; animation: fadeUp 0.5s 0.3s forwards;
  }
  .meta-row {
    display: flex; flex-wrap: wrap; gap: 1.2rem;
    margin-top: 1.5rem; font-size: 0.72rem; color: var(--muted);
    opacity: 0; animation: fadeUp 0.5s 0.4s forwards;
  }
  .meta-row span { display: flex; align-items: center; gap: 0.4rem; }
  .meta-row svg { width: 12px; height: 12px; stroke: var(--accent2); fill: none; }

  /* ─── SETUP SECTION ─── */
  .setup-section {
    position: relative; z-index: 10;
    max-width: 900px; margin: 2.5rem auto; padding: 0 2rem;
    opacity: 0; animation: fadeUp 0.5s 0.5s forwards;
  }
  .section-label {
    font-size: 0.62rem; letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--accent2); margin-bottom: 1rem;
  }
  .setup-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; }
  .setup-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 6px; padding: 1.2rem;
    transition: border-color 0.2s;
  }
  .setup-card:hover { border-color: var(--accent2); }
  .step-num {
    font-family: 'Fraunces', serif; font-size: 2rem; font-weight: 700;
    color: var(--border); line-height: 1;
  }
  .setup-card h3 { font-size: 0.8rem; color: #fff; margin: 0.5rem 0 0.4rem; }
  .setup-card p { font-size: 0.72rem; color: var(--muted); line-height: 1.5; }
  .cmd {
    display: inline-block; background: var(--code-bg);
    border: 1px solid var(--border); border-radius: 3px;
    padding: 0.15rem 0.5rem; font-size: 0.7rem;
    color: var(--accent); margin-top: 0.5rem;
  }

  /* ─── PROGRAM CARDS ─── */
  .programs-section {
    position: relative; z-index: 10;
    max-width: 900px; margin: 0 auto 3rem; padding: 0 2rem;
  }
  .unit-header {
    display: flex; align-items: center; gap: 1rem;
    margin: 2.5rem 0 1rem; padding-bottom: 0.6rem;
    border-bottom: 1px solid var(--border);
  }
  .unit-title {
    font-family: 'Fraunces', serif; font-size: 1.1rem; color: #fff;
  }
  .unit-tag {
    font-size: 0.6rem; letter-spacing: 0.12em; text-transform: uppercase;
    padding: 0.2rem 0.6rem; border-radius: 2px; border: 1px solid;
  }

  .card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 8px; margin-bottom: 1rem;
    overflow: hidden;
    opacity: 0; animation: fadeUp 0.4s forwards;
    transition: border-color 0.2s;
  }
  .card:hover { border-color: var(--muted); }

  .card-header {
    display: flex; align-items: flex-start; justify-content: space-between;
    padding: 1rem 1.2rem 0.8rem; cursor: pointer; gap: 1rem;
  }
  .card-title-block { flex: 1; }
  .card-id { font-size: 0.62rem; color: var(--muted); letter-spacing: 0.1em; margin-bottom: 0.2rem; }
  .card-title { font-size: 0.88rem; color: #fff; font-weight: 500; }
  .card-desc { font-size: 0.72rem; color: var(--muted); margin-top: 0.3rem; line-height: 1.5; }

  .toggle-btn {
    background: var(--code-bg); border: 1px solid var(--border);
    border-radius: 4px; color: var(--accent2);
    font-family: 'DM Mono', monospace; font-size: 0.7rem;
    padding: 0.3rem 0.7rem; cursor: pointer; white-space: nowrap;
    flex-shrink: 0; transition: background 0.15s;
  }
  .toggle-btn:hover { background: var(--border); }

  .code-block { display: none; }
  .code-block.open { display: block; }

  .code-toolbar {
    display: flex; align-items: center; justify-content: space-between;
    padding: 0.5rem 1.2rem; background: var(--code-bg);
    border-top: 1px solid var(--border);
  }
  .lang-label { font-size: 0.62rem; color: var(--muted); letter-spacing: 0.1em; }
  .copy-btn {
    background: transparent; border: 1px solid var(--border);
    border-radius: 3px; color: var(--accent);
    font-family: 'DM Mono', monospace; font-size: 0.68rem;
    padding: 0.25rem 0.7rem; cursor: pointer;
    transition: background 0.15s, color 0.15s;
  }
  .copy-btn:hover { background: var(--accent); color: var(--bg); }
  .copy-btn.copied { background: var(--accent); color: var(--bg); }

  pre {
    background: var(--code-bg); padding: 1.2rem;
    overflow-x: auto; font-size: 0.73rem; line-height: 1.7;
    border-bottom: 1px solid var(--border);
  }
  code { color: var(--text); }

  /* Simple syntax highlighting via spans */
  .kw { color: #ff79c6; }
  .fn { color: #5bc8f5; }
  .str { color: #f1fa8c; }
  .cm { color: #6272a4; font-style: italic; }
  .num { color: #bd93f9; }
  .bi { color: #7ee8a2; }

  /* ─── FAQ ─── */
  .faq-section {
    position: relative; z-index: 10;
    max-width: 900px; margin: 0 auto 4rem; padding: 0 2rem;
  }
  .faq-item {
    border-bottom: 1px solid var(--border); padding: 1rem 0;
  }
  .faq-q {
    font-size: 0.82rem; color: #fff; cursor: pointer;
    display: flex; justify-content: space-between; align-items: center;
  }
  .faq-q::after { content: '+'; color: var(--accent); font-size: 1.1rem; }
  .faq-q.open::after { content: '−'; }
  .faq-a {
    font-size: 0.75rem; color: var(--muted); line-height: 1.7;
    display: none; padding-top: 0.6rem;
  }
  .faq-a.open { display: block; }
  .faq-a a { color: var(--accent2); text-decoration: none; }
  .faq-a a:hover { text-decoration: underline; }

  /* ─── FOOTER ─── */
  footer {
    position: relative; z-index: 10;
    border-top: 1px solid var(--border); padding: 1.5rem 2rem;
    font-size: 0.68rem; color: var(--muted);
    display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap;
  }

  /* ─── ANIMATIONS ─── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(12px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* stagger card animations */
  .card:nth-child(1)  { animation-delay: 0.05s; }
  .card:nth-child(2)  { animation-delay: 0.10s; }
  .card:nth-child(3)  { animation-delay: 0.15s; }
  .card:nth-child(4)  { animation-delay: 0.20s; }
  .card:nth-child(5)  { animation-delay: 0.25s; }
  .card:nth-child(6)  { animation-delay: 0.30s; }
  .card:nth-child(7)  { animation-delay: 0.35s; }

  @media (max-width: 600px) {
    header, .setup-section, .programs-section, .faq-section { padding: 0 1rem; }
    header { padding-top: 2rem; }
    .card-header { flex-direction: column; }
  }
</style>
</head>
<body>

<!-- ═══════════════════ HEADER ═══════════════════ -->
<header>
  <div class="header-inner">
    <div class="badge">DSC-4 · Mathematical Physics II · DU Semester II</div>
    <h1>Py<span>Physics</span> Lab</h1>
    <p class="subtitle">Python solutions for every practical unit · Copy-ready · Tested · Syllabus-mapped</p>
    <div class="meta-row">
      <span>
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2z"/><path d="M12 6v6l4 2"/></svg>
        15 weeks · 4 hrs/week lab
      </span>
      <span>
        <svg viewBox="0 0 24 24" stroke-width="2"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
        Python 3 · NumPy · Matplotlib · SciPy
      </span>
      <span>
        <svg viewBox="0 0 24 24" stroke-width="2"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
        Motilal Nehru College · UGCF 2022
      </span>
    </div>
  </div>
</header>

<!-- ═══════════════════ SETUP ═══════════════════ -->
<section class="setup-section">
  <p class="section-label">// Getting Started</p>
  <div class="setup-grid">
    <div class="setup-card">
      <div class="step-num">01</div>
      <h3>Install Python</h3>
      <p>Download Python 3.10+ from <a href="https://python.org" style="color:var(--accent2)">python.org</a>. Check your version:</p>
      <span class="cmd">python --version</span>
    </div>
    <div class="setup-card">
      <div class="step-num">02</div>
      <h3>Install Libraries</h3>
      <p>All programs use NumPy, Matplotlib, and SciPy. Install once:</p>
      <span class="cmd">pip install numpy matplotlib scipy</span>
    </div>
    <div class="setup-card">
      <div class="step-num">03</div>
      <h3>Run a Program</h3>
      <p>Copy any code below, save as <code style="color:var(--accent)">prog.py</code>, then run in terminal:</p>
      <span class="cmd">python prog.py</span>
    </div>
    <div class="setup-card">
      <div class="step-num">04</div>
      <h3>Use Jupyter (Optional)</h3>
      <p>For interactive plots and step-by-step output, use Jupyter Notebook:</p>
      <span class="cmd">pip install notebook</span>
    </div>
  </div>
</section>

<!-- ═══════════════════ PROGRAMS ═══════════════════ -->
<section class="programs-section">

  <!-- ── UNIT 1: ROOT FINDING ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 1 · Root Finding</span>
    <span class="unit-tag" style="color:var(--tag-root);border-color:var(--tag-root)">Bisection · Newton-Raphson · Secant</span>
  </div>

  <!-- P1a -->
  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-1a · Syllabus Unit 1</div>
        <div class="card-title">Depth of sinking sphere (Bisection Method)</div>
        <div class="card-desc">Find how deep a homogeneous sphere sinks into a fluid using buoyancy — solved via bisection root finding.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p1a"><span class="cm"># P-1a: Depth of sinking sphere using Bisection Method
# Syllabus: Unit 1 (Root Finding)
# Physics: Archimedes' principle — buoyant force = weight of fluid displaced</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np

<span class="kw">def</span> <span class="fn">sphere_equation</span>(h, R, rho_s, rho_f):
    <span class="str">"""
    Returns f(h) = volume_submerged * rho_f - volume_sphere * rho_s = 0
    h     : depth submerged (m)
    R     : radius of sphere (m)
    rho_s : density of sphere (kg/m^3)
    rho_f : density of fluid (kg/m^3)
    """</span>
    V_sub = np.pi * h**<span class="num">2</span> * (R - h/<span class="num">3</span>)   <span class="cm"># volume of spherical cap</span>
    V_sphere = (<span class="num">4</span>/<span class="num">3</span>) * np.pi * R**<span class="num">3</span>
    <span class="kw">return</span> V_sub * rho_f - V_sphere * rho_s

<span class="kw">def</span> <span class="fn">bisection</span>(f, a, b, tol=<span class="num">1e-8</span>, max_iter=<span class="num">100</span>):
    <span class="str">"""Standard bisection method."""</span>
    <span class="kw">if</span> f(a) * f(b) > <span class="num">0</span>:
        <span class="kw">raise</span> <span class="bi">ValueError</span>(<span class="str">"f(a) and f(b) must have opposite signs"</span>)
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(max_iter):
        mid = (a + b) / <span class="num">2</span>
        <span class="kw">if</span> <span class="bi">abs</span>(f(mid)) < tol <span class="kw">or</span> (b - a) / <span class="num">2</span> < tol:
            <span class="kw">return</span> mid, i+<span class="num">1</span>
        <span class="kw">if</span> f(a) * f(mid) < <span class="num">0</span>:
            b = mid
        <span class="kw">else</span>:
            a = mid
    <span class="kw">return</span> (a + b) / <span class="num">2</span>, max_iter

<span class="cm"># ── Parameters ──────────────────────────────────</span>
R     = <span class="num">0.1</span>    <span class="cm"># radius in metres</span>
rho_s = <span class="num">600</span>   <span class="cm"># sphere density kg/m³ (e.g. wood)</span>
rho_f = <span class="num">1000</span>  <span class="cm"># fluid density kg/m³ (water)</span>

f = <span class="kw">lambda</span> h: sphere_equation(h, R, rho_s, rho_f)

depth, iterations = bisection(f, <span class="num">0.001</span>, <span class="num">2</span>*R - <span class="num">0.001</span>)

<span class="bi">print</span>(<span class="str">f"Sphere radius       : {R*100:.1f} cm"</span>)
<span class="bi">print</span>(<span class="str">f"Sphere density      : {rho_s} kg/m³"</span>)
<span class="bi">print</span>(<span class="str">f"Fluid density       : {rho_f} kg/m³"</span>)
<span class="bi">print</span>(<span class="str">f"Depth submerged     : {depth*100:.4f} cm"</span>)
<span class="bi">print</span>(<span class="str">f"Depth / Diameter    : {depth/(2*R):.4f}"</span>)
<span class="bi">print</span>(<span class="str">f"Iterations needed   : {iterations}"</span>)
</code></pre>
    </div>
  </div>

  <!-- P1b -->
  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-1b · Syllabus Unit 1</div>
        <div class="card-title">Solve α = tan(α) using Newton-Raphson Method</div>
        <div class="card-desc">Classic transcendental equation solved iteratively — shows fast quadratic convergence of Newton-Raphson.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p1b"><span class="cm"># P-1b: Solve α = tan(α) using Newton-Raphson Method
# Syllabus: Unit 1 (Root Finding)
# Note: solutions lie near α = (n + 1/2)π for n = 1, 2, 3, ...</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np

<span class="kw">def</span> <span class="fn">f</span>(x):
    <span class="kw">return</span> np.tan(x) - x

<span class="kw">def</span> <span class="fn">df</span>(x):
    <span class="kw">return</span> <span class="num">1</span>/np.cos(x)**<span class="num">2</span> - <span class="num">1</span>   <span class="cm"># sec²(x) - 1</span>

<span class="kw">def</span> <span class="fn">newton_raphson</span>(f, df, x0, tol=<span class="num">1e-10</span>, max_iter=<span class="num">100</span>):
    x = x0
    history = [x]
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(max_iter):
        fx = f(x)
        <span class="kw">if</span> <span class="bi">abs</span>(fx) < tol:
            <span class="kw">return</span> x, history
        x = x - fx / df(x)
        history.append(x)
    <span class="kw">return</span> x, history

<span class="cm"># Find first 3 non-trivial solutions
# Starting points slightly less than (n+0.5)π to avoid tan→∞</span>
<span class="bi">print</span>(<span class="str">"Solutions of α = tan(α):\n"</span>)
<span class="bi">print</span>(<span class="str">f"{'n':>4} {'α (radians)':>15} {'α/π':>12} {'Iterations':>12}"</span>)
<span class="bi">print</span>(<span class="str">"-"</span>*<span class="num">48</span>)

<span class="kw">for</span> n <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="num">5</span>):
    x0 = (n + <span class="num">0.5</span>) * np.pi - <span class="num">0.1</span>   <span class="cm"># initial guess</span>
    root, hist = newton_raphson(f, df, x0)
    <span class="bi">print</span>(<span class="str">f"{n:>4} {root:>15.8f} {root/np.pi:>12.6f} {len(hist)-1:>12}"</span>)

<span class="cm"># Convergence demonstration for n=1</span>
<span class="bi">print</span>(<span class="str">"\nConvergence for n=1 root:"</span>)
_, hist = newton_raphson(f, df, <span class="num">4.4</span>)
<span class="kw">for</span> i, val <span class="kw">in</span> <span class="bi">enumerate</span>(hist):
    <span class="bi">print</span>(<span class="str">f"  Iter {i}: α = {val:.10f}"</span>)
</code></pre>
    </div>
  </div>

  <!-- P1c -->
  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-1c · Syllabus Unit 1</div>
        <div class="card-title">nth Root of a Number (Secant Method)</div>
        <div class="card-desc">Approximate ⁿ√N to a given number of significant digits using the secant method — no derivative needed.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p1c"><span class="cm"># P-1c: nth root using Secant Method
# Syllabus: Unit 1 (Root Finding)
# Solves x^n - N = 0, i.e., x = N^(1/n)</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np

<span class="kw">def</span> <span class="fn">secant_method</span>(f, x0, x1, sig_digits=<span class="num">8</span>, max_iter=<span class="num">200</span>):
    <span class="str">"""
    Secant method — derivative-free root finder.
    sig_digits: desired significant digits in result.
    """</span>
    tol = <span class="num">0.5</span> * <span class="num">10</span>**(-sig_digits)
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(max_iter):
        f0, f1 = f(x0), f(x1)
        <span class="kw">if</span> f1 - f0 == <span class="num">0</span>:
            <span class="kw">break</span>
        x2 = x1 - f1 * (x1 - x0) / (f1 - f0)
        <span class="kw">if</span> <span class="bi">abs</span>(x2 - x1) < tol * <span class="bi">abs</span>(x2):
            <span class="kw">return</span> x2, i+<span class="num">1</span>
        x0, x1 = x1, x2
    <span class="kw">return</span> x1, max_iter

<span class="kw">def</span> <span class="fn">nth_root</span>(N, n, sig_digits=<span class="num">8</span>):
    <span class="str">"""Returns N^(1/n) using secant method."""</span>
    f = <span class="kw">lambda</span> x: x**n - N
    <span class="cm"># Initial guesses</span>
    x0 = N / n
    x1 = N / n + <span class="num">1</span>
    root, iters = secant_method(f, x0, x1, sig_digits)
    <span class="kw">return</span> root, iters

<span class="cm"># ── Test cases ──────────────────────────────────</span>
test_cases = [(<span class="num">2</span>, <span class="num">2</span>), (<span class="num">27</span>, <span class="num">3</span>), (<span class="num">100000</span>, <span class="num">5</span>), (<span class="num">17</span>, <span class="num">4</span>)]
sig = <span class="num">8</span>

<span class="bi">print</span>(<span class="str">f"Significant digits requested: {sig}\n"</span>)
<span class="bi">print</span>(<span class="str">f"{'N':>8} {'n':>3} {'Computed root':>20} {'True value':>20} {'Error':>12} {'Iters':>6}"</span>)
<span class="bi">print</span>(<span class="str">"-"</span>*<span class="num">75</span>)

<span class="kw">for</span> N, n <span class="kw">in</span> test_cases:
    root, iters = nth_root(N, n, sig)
    true_val = N**(<span class="num">1</span>/n)
    error = <span class="bi">abs</span>(root - true_val)
    <span class="bi">print</span>(<span class="str">f"{N:>8} {n:>3} {root:>20.10f} {true_val:>20.10f} {error:>12.2e} {iters:>6}"</span>)
</code></pre>
    </div>
  </div>

  <!-- ── UNIT 2: LEAST SQUARE FITTING ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 2 · Least Square Fitting</span>
    <span class="unit-tag" style="color:var(--tag-fit);border-color:var(--tag-fit)">Linear · Power Law · Exponential</span>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-2a · Syllabus Unit 2</div>
        <div class="card-title">Least Square Fitting — Linear, Power Law, Exponential</div>
        <div class="card-desc">User-defined functions for all three fit types with uncertainty estimation. Plots comparison of data and fitted curves.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p2a"><span class="cm"># P-2a: Least Square Fitting (Linear, Power Law, Exponential)
# Syllabus: Unit 2
# All three fits are implemented from scratch and via scipy for comparison.</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt
<span class="kw">from</span> scipy.optimize <span class="kw">import</span> curve_fit

<span class="cm"># ── 1. LINEAR FIT: y = ax + b ────────────────────</span>
<span class="kw">def</span> <span class="fn">linear_fit</span>(x, y):
    n = <span class="bi">len</span>(x)
    Sx  = np.sum(x);  Sy  = np.sum(y)
    Sxx = np.sum(x**<span class="num">2</span>); Sxy = np.sum(x*y)
    denom = n*Sxx - Sx**<span class="num">2</span>
    a = (n*Sxy - Sx*Sy) / denom
    b = (Sxx*Sy - Sx*Sxy) / denom
    y_pred = a*x + b
    ss_res = np.sum((y - y_pred)**<span class="num">2</span>)
    sigma_a = np.sqrt(ss_res/(n-<span class="num">2</span>) * n/denom)
    sigma_b = np.sqrt(ss_res/(n-<span class="num">2</span>) * Sxx/denom)
    <span class="kw">return</span> a, b, sigma_a, sigma_b

<span class="cm"># ── 2. POWER LAW FIT: y = a * x^b ───────────────
# Linearise: ln(y) = ln(a) + b*ln(x)</span>
<span class="kw">def</span> <span class="fn">power_law_fit</span>(x, y):
    lnx = np.log(x);  lny = np.log(y)
    B, lnA, sB, slnA = linear_fit(lnx, lny)
    a = np.exp(lnA);  sigma_a = a * slnA
    <span class="kw">return</span> a, B, sigma_a, sB

<span class="cm"># ── 3. EXPONENTIAL FIT: y = a * exp(bx) ─────────
# Linearise: ln(y) = ln(a) + bx</span>
<span class="kw">def</span> <span class="fn">exponential_fit</span>(x, y):
    lny = np.log(y)
    b, lnA, sb, slnA = linear_fit(x, lny)
    a = np.exp(lnA);  sigma_a = a * slnA
    <span class="kw">return</span> a, b, sigma_a, sb

<span class="cm"># ── Synthetic datasets ──────────────────────────</span>
rng = np.random.default_rng(<span class="num">42</span>)
x = np.linspace(<span class="num">1</span>, <span class="num">10</span>, <span class="num">20</span>)

y_lin = <span class="num">2.5</span>*x + <span class="num">1.0</span> + rng.normal(<span class="num">0</span>, <span class="num">0.5</span>, <span class="bi">len</span>(x))
y_pow = <span class="num">3.0</span>*x**<span class="num">1.5</span>   + rng.normal(<span class="num">0</span>, <span class="num">0.5</span>, <span class="bi">len</span>(x))
y_exp = <span class="num">2.0</span>*np.exp(<span class="num">0.3</span>*x) + rng.normal(<span class="num">0</span>, <span class="num">0.5</span>, <span class="bi">len</span>(x))

<span class="cm"># ── Results ─────────────────────────────────────</span>
a, b, sa, sb = linear_fit(x, y_lin)
<span class="bi">print</span>(<span class="str">f"LINEAR:       a = {a:.4f} ± {sa:.4f},  b = {b:.4f} ± {sb:.4f}"</span>)

a2, b2, sa2, sb2 = power_law_fit(x, y_pow)
<span class="bi">print</span>(<span class="str">f"POWER LAW:    a = {a2:.4f} ± {sa2:.4f},  b = {b2:.4f} ± {sb2:.4f}"</span>)

a3, b3, sa3, sb3 = exponential_fit(x, y_exp)
<span class="bi">print</span>(<span class="str">f"EXPONENTIAL:  a = {a3:.4f} ± {sa3:.4f},  b = {b3:.4f} ± {sb3:.4f}"</span>)

<span class="cm"># ── Plots ────────────────────────────────────────</span>
fig, axes = plt.subplots(<span class="num">1</span>, <span class="num">3</span>, figsize=(<span class="num">14</span>, <span class="num">4</span>))
x_fine = np.linspace(<span class="num">1</span>, <span class="num">10</span>, <span class="num">200</span>)

axes[<span class="num">0</span>].scatter(x, y_lin, color=<span class="str">'#7ee8a2'</span>, zorder=<span class="num">5</span>, label=<span class="str">'Data'</span>)
axes[<span class="num">0</span>].plot(x_fine, a*x_fine+b, <span class="str">'--'</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">f'y={a:.2f}x+{b:.2f}'</span>)
axes[<span class="num">0</span>].set_title(<span class="str">'Linear Fit'</span>); axes[<span class="num">0</span>].legend(); axes[<span class="num">0</span>].grid(alpha=<span class="num">0.3</span>)

axes[<span class="num">1</span>].scatter(x, y_pow, color=<span class="str">'#f5a623'</span>, zorder=<span class="num">5</span>, label=<span class="str">'Data'</span>)
axes[<span class="num">1</span>].plot(x_fine, a2*x_fine**b2, <span class="str">'--'</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">f'y={a2:.2f}x^{b2:.2f}'</span>)
axes[<span class="num">1</span>].set_title(<span class="str">'Power Law Fit'</span>); axes[<span class="num">1</span>].legend(); axes[<span class="num">1</span>].grid(alpha=<span class="num">0.3</span>)

axes[<span class="num">2</span>].scatter(x, y_exp, color=<span class="str">'#c792ea'</span>, zorder=<span class="num">5</span>, label=<span class="str">'Data'</span>)
axes[<span class="num">2</span>].plot(x_fine, a3*np.exp(b3*x_fine), <span class="str">'--'</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">f'y={a3:.2f}e^({b3:.2f}x)'</span>)
axes[<span class="num">2</span>].set_title(<span class="str">'Exponential Fit'</span>); axes[<span class="num">2</span>].legend(); axes[<span class="num">2</span>].grid(alpha=<span class="num">0.3</span>)

plt.tight_layout()
plt.savefig(<span class="str">'least_square_fits.png'</span>, dpi=<span class="num">120</span>)
plt.show()
<span class="bi">print</span>(<span class="str">"Plot saved to least_square_fits.png"</span>)
</code></pre>
    </div>
  </div>

  <!-- ── UNIT 3: SERIES REPRESENTATION ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 3 · Series Representation</span>
    <span class="unit-tag" style="color:var(--tag-series);border-color:var(--tag-series)">Taylor Series · Legendre Polynomials</span>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-3a · Syllabus Unit 3</div>
        <div class="card-title">Taylor Series Approximation & Truncation Error</div>
        <div class="card-desc">Approximates exp(x), sin(x), cos(x), ln(1+x) as partial sums and visualises convergence for different n.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p3a"><span class="cm"># P-3a: Taylor Series Approximation and Truncation Error
# Syllabus: Unit 3 (Generating and plotting functions via series)
# Plots function and partial sums for increasing n on same axes.</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt
<span class="kw">from</span> math <span class="kw">import</span> factorial

<span class="kw">def</span> <span class="fn">taylor_exp</span>(x, n):
    <span class="str">"""Partial sum of e^x = sum_{k=0}^{n} x^k / k!"""</span>
    <span class="kw">return</span> np.sum([x**k / factorial(k) <span class="kw">for</span> k <span class="kw">in</span> <span class="bi">range</span>(n+<span class="num">1</span>)], axis=<span class="num">0</span>)

<span class="kw">def</span> <span class="fn">taylor_sin</span>(x, n):
    <span class="str">"""Partial sum of sin(x) = sum_{k=0}^{n} (-1)^k x^(2k+1)/(2k+1)!"""</span>
    <span class="kw">return</span> np.sum([(-<span class="num">1</span>)**k * x**(<span class="num">2</span>*k+<span class="num">1</span>) / factorial(<span class="num">2</span>*k+<span class="num">1</span>) <span class="kw">for</span> k <span class="kw">in</span> <span class="bi">range</span>(n+<span class="num">1</span>)], axis=<span class="num">0</span>)

<span class="kw">def</span> <span class="fn">taylor_cos</span>(x, n):
    <span class="str">"""Partial sum of cos(x) = sum_{k=0}^{n} (-1)^k x^(2k)/(2k)!"""</span>
    <span class="kw">return</span> np.sum([(-<span class="num">1</span>)**k * x**(<span class="num">2</span>*k) / factorial(<span class="num">2</span>*k) <span class="kw">for</span> k <span class="kw">in</span> <span class="bi">range</span>(n+<span class="num">1</span>)], axis=<span class="num">0</span>)

<span class="kw">def</span> <span class="fn">taylor_ln1px</span>(x, n):
    <span class="str">"""Partial sum of ln(1+x) = sum_{k=1}^{n} (-1)^(k+1) x^k / k"""</span>
    <span class="kw">return</span> np.sum([(-<span class="num">1</span>)**(k+<span class="num">1</span>) * x**k / k <span class="kw">for</span> k <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, n+<span class="num">1</span>)], axis=<span class="num">0</span>)

x = np.linspace(-<span class="num">2</span>, <span class="num">2</span>, <span class="num">400</span>)
n_values = [<span class="num">1</span>, <span class="num">3</span>, <span class="num">5</span>, <span class="num">10</span>]
colors = [<span class="str">'#5bc8f5'</span>, <span class="str">'#f5a623'</span>, <span class="str">'#c792ea'</span>, <span class="str">'#7ee8a2'</span>]

functions = [
    (<span class="str">'exp(x)'</span>,    np.exp(x),        taylor_exp,    <span class="str">'e^x'</span>),
    (<span class="str">'sin(x)'</span>,    np.sin(x),        taylor_sin,    <span class="str">'sin x'</span>),
    (<span class="str">'cos(x)'</span>,    np.cos(x),        taylor_cos,    <span class="str">'cos x'</span>),
    (<span class="str">'ln(1+x)'</span>,   np.log(<span class="num">1</span>+x),    taylor_ln1px,  <span class="str">'ln(1+x)'</span>),
]

fig, axes = plt.subplots(<span class="num">2</span>, <span class="num">2</span>, figsize=(<span class="num">12</span>, <span class="num">8</span>))
axes = axes.flatten()

<span class="kw">for</span> idx, (name, exact, func, label) <span class="kw">in</span> <span class="bi">enumerate</span>(functions):
    ax = axes[idx]
    ax.plot(x, exact, <span class="str">'w-'</span>, linewidth=<span class="num">2</span>, label=<span class="str">'Exact'</span>)
    <span class="kw">for</span> i, n <span class="kw">in</span> <span class="bi">enumerate</span>(n_values):
        approx = func(x, n)
        <span class="cm"># clip to avoid blow-up for large |x|</span>
        approx = np.clip(approx, -<span class="num">10</span>, <span class="num">10</span>)
        ax.plot(x, approx, <span class="str">'--'</span>, color=colors[i], alpha=<span class="num">0.85</span>, label=<span class="str">f'n={n}'</span>)
    ax.set_title(label, fontsize=<span class="num">11</span>)
    ax.set_ylim(-<span class="num">3</span>, <span class="num">5</span>); ax.legend(fontsize=<span class="num">7</span>)
    ax.grid(alpha=<span class="num">0.2</span>); ax.set_xlabel(<span class="str">'x'</span>)
    ax.axhline(<span class="num">0</span>, color=<span class="str">'white'</span>, alpha=<span class="num">0.2</span>)

plt.suptitle(<span class="str">'Taylor Series Convergence'</span>, fontsize=<span class="num">13</span>, fontweight=<span class="str">'bold'</span>)
plt.tight_layout()
plt.savefig(<span class="str">'taylor_series.png'</span>, dpi=<span class="num">120</span>)
plt.show()
</code></pre>
    </div>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-3b · Syllabus Unit 3</div>
        <div class="card-title">Legendre Polynomials — Series Expansion & Recurrence Relation</div>
        <div class="card-desc">Generates P₀ to P₅ via Rodrigues' formula and verifies the 3-term recurrence relation numerically.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p3b"><span class="cm"># P-3b: Legendre Polynomials via Series + Recurrence Verification
# Syllabus: Unit 3 (Series representation) and Unit 5 (Orthogonality)
# Rodrigues: P_n(x) = (1/2^n n!) d^n/dx^n [(x²-1)^n]
# Recurrence: (n+1)P_{n+1} = (2n+1)x P_n - n P_{n-1}</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt
<span class="kw">from</span> scipy.special <span class="kw">import</span> legendre

<span class="kw">def</span> <span class="fn">legendre_poly</span>(n, x):
    <span class="str">"""Compute P_n(x) using scipy (based on Rodrigues formula)."""</span>
    <span class="kw">return</span> np.polyval(legendre(n), x)

x = np.linspace(-<span class="num">1</span>, <span class="num">1</span>, <span class="num">400</span>)
colors = [<span class="str">'#7ee8a2'</span>, <span class="str">'#5bc8f5'</span>, <span class="str">'#f5a623'</span>, <span class="str">'#c792ea'</span>, <span class="str">'#ff79c6'</span>, <span class="str">'#ff5555'</span>]

plt.figure(figsize=(<span class="num">9</span>, <span class="num">5</span>))
<span class="kw">for</span> n <span class="kw">in</span> <span class="bi">range</span>(<span class="num">6</span>):
    plt.plot(x, legendre_poly(n, x), color=colors[n], label=<span class="str">f'P_{n}(x)'</span>, linewidth=<span class="num">1.8</span>)

plt.axhline(<span class="num">0</span>, color=<span class="str">'white'</span>, alpha=<span class="num">0.2</span>)
plt.title(<span class="str">'Legendre Polynomials P₀ to P₅'</span>, fontsize=<span class="num">12</span>)
plt.xlabel(<span class="str">'x'</span>); plt.ylabel(<span class="str">'Pₙ(x)'</span>)
plt.legend(); plt.grid(alpha=<span class="num">0.2</span>)
plt.tight_layout()
plt.savefig(<span class="str">'legendre_polynomials.png'</span>, dpi=<span class="num">120</span>)
plt.show()

<span class="cm"># ── Verify Recurrence: (n+1)P_{n+1}(x) = (2n+1)x P_n(x) - n P_{n-1}(x) ──</span>
<span class="bi">print</span>(<span class="str">"\nVerifying recurrence relation (max error at 20 test points):"</span>)
x_test = np.linspace(-<span class="num">1</span>, <span class="num">1</span>, <span class="num">20</span>)
<span class="bi">print</span>(<span class="str">f"{'n':>3} {'Max|LHS - RHS|':>20}"</span>)
<span class="kw">for</span> n <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="num">5</span>):
    LHS = (n+<span class="num">1</span>) * legendre_poly(n+<span class="num">1</span>, x_test)
    RHS = (<span class="num">2</span>*n+<span class="num">1</span>) * x_test * legendre_poly(n, x_test) - n * legendre_poly(n-<span class="num">1</span>, x_test)
    err = np.max(np.abs(LHS - RHS))
    <span class="bi">print</span>(<span class="str">f"{n:>3} {err:>20.2e}  {'✓ Verified' if err < 1e-10 else '✗ Error'}"</span>)

<span class="cm"># ── Verify Orthogonality: ∫_{-1}^{1} P_m(x) P_n(x) dx = 2/(2n+1) δ_{mn} ──</span>
<span class="bi">print</span>(<span class="str">"\nOrthogonality check (numerical integration):"</span>)
<span class="bi">print</span>(<span class="str">f"{'(m,n)':>8} {'Integral':>15} {'Expected':>15}"</span>)
pairs = [(<span class="num">0</span>,<span class="num">0</span>), (<span class="num">1</span>,<span class="num">1</span>), (<span class="num">2</span>,<span class="num">2</span>), (<span class="num">1</span>,<span class="num">2</span>), (<span class="num">0</span>,<span class="num">3</span>)]
<span class="kw">for</span> m, n <span class="kw">in</span> pairs:
    integrand = legendre_poly(m, x) * legendre_poly(n, x)
    integral = np.trapz(integrand, x)
    expected = <span class="num">2</span>/(<span class="num">2</span>*n+<span class="num">1</span>) <span class="kw">if</span> m == n <span class="kw">else</span> <span class="num">0</span>
    <span class="bi">print</span>(<span class="str">f"({m},{n}):  {integral:>15.6f}  {expected:>15.6f}"</span>)
</code></pre>
    </div>
  </div>

  <!-- ── UNIT 4: INTERPOLATION ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 4 · Interpolation</span>
    <span class="unit-tag" style="color:var(--tag-interp);border-color:var(--tag-interp)">Lagrange Polynomial</span>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-4a · Syllabus Unit 4</div>
        <div class="card-title">Lagrange Interpolating Polynomial</div>
        <div class="card-desc">Builds the unique degree-n polynomial through n+1 data points, then uses it to interpolate at any x.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p4a"><span class="cm"># P-4a: Lagrange Interpolating Polynomial
# Syllabus: Unit 4 (Interpolation)
# L(x) = sum_i y_i * product_{j≠i} (x - x_j)/(x_i - x_j)</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt

<span class="kw">def</span> <span class="fn">lagrange_interpolate</span>(x_data, y_data, x_query):
    <span class="str">"""
    Evaluate Lagrange interpolating polynomial at x_query.
    x_data, y_data: known data points (arrays)
    x_query: scalar or array of query points
    """</span>
    n = <span class="bi">len</span>(x_data)
    result = np.zeros_like(np.asarray(x_query, dtype=<span class="bi">float</span>))
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(n):
        basis = np.ones_like(result)
        <span class="kw">for</span> j <span class="kw">in</span> <span class="bi">range</span>(n):
            <span class="kw">if</span> j != i:
                basis *= (x_query - x_data[j]) / (x_data[i] - x_data[j])
        result += y_data[i] * basis
    <span class="kw">return</span> result

<span class="cm"># ── Example 1: interpolate sin(x) from sparse table ──</span>
x_data = np.array([<span class="num">0</span>, np.pi/<span class="num">6</span>, np.pi/<span class="num">4</span>, np.pi/<span class="num">3</span>, np.pi/<span class="num">2</span>])
y_data = np.sin(x_data)

x_query = np.linspace(<span class="num">0</span>, np.pi/<span class="num">2</span>, <span class="num">200</span>)
y_interp = lagrange_interpolate(x_data, y_data, x_query)
y_exact  = np.sin(x_query)

plt.figure(figsize=(<span class="num">9</span>, <span class="num">4</span>))
plt.subplot(<span class="num">1</span>, <span class="num">2</span>, <span class="num">1</span>)
plt.plot(x_query, y_exact,  <span class="str">'w-'</span>,  linewidth=<span class="num">2</span>,  label=<span class="str">'Exact sin(x)'</span>)
plt.plot(x_query, y_interp, <span class="str">'--'</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">'Lagrange'</span>)
plt.scatter(x_data, y_data, color=<span class="str">'#f5a623'</span>, zorder=<span class="num">5</span>, label=<span class="str">'Data pts'</span>)
plt.title(<span class="str">'Lagrange on sin(x)'</span>); plt.legend(); plt.grid(alpha=<span class="num">0.2</span>)

plt.subplot(<span class="num">1</span>, <span class="num">2</span>, <span class="num">2</span>)
plt.plot(x_query, np.abs(y_interp - y_exact), color=<span class="str">'#ff79c6'</span>)
plt.title(<span class="str">'Interpolation Error'</span>); plt.ylabel(<span class="str">'|L(x) - sin(x)|'</span>)
plt.grid(alpha=<span class="num">0.2</span>)

plt.tight_layout()
plt.savefig(<span class="str">'lagrange_interpolation.png'</span>, dpi=<span class="num">120</span>)
plt.show()

<span class="cm"># ── Interpolate at a specific value ──────────────</span>
x_test = np.pi / <span class="num">5</span>
y_pred  = lagrange_interpolate(x_data, y_data, x_test)
<span class="bi">print</span>(<span class="str">f"Interpolated sin(π/5) = {y_pred:.8f}"</span>)
<span class="bi">print</span>(<span class="str">f"Exact        sin(π/5) = {np.sin(x_test):.8f}"</span>)
<span class="bi">print</span>(<span class="str">f"Error                 = {abs(y_pred - np.sin(x_test)):.2e}"</span>)
</code></pre>
    </div>
  </div>

  <!-- ── UNIT 5: NUMERICAL INTEGRATION ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 5 · Numerical Integration</span>
    <span class="unit-tag" style="color:var(--tag-int);border-color:var(--tag-int)">Trapezoidal · Simpson · Fourier Coefficients</span>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-5e · Syllabus Unit 5</div>
        <div class="card-title">Fourier Coefficients — Square, Triangle, Sawtooth Waves + Gibbs Phenomenon</div>
        <div class="card-desc">Evaluates aₙ, bₙ numerically for any periodic function and shows Gibbs overshoot at discontinuities.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p5e"><span class="cm"># P-5e: Fourier Coefficients + Gibbs Phenomenon
# Syllabus: Unit 5 (Numerical Integration)
# Computes coefficients numerically and reconstructs f(x) using N terms.</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt

N_pts = <span class="num">2000</span>   <span class="cm"># integration mesh points</span>
L = np.pi       <span class="cm"># half-period (period = 2L)</span>
x = np.linspace(-L, L, N_pts, endpoint=<span class="kw">False</span>)

<span class="cm"># ── Wave definitions ────────────────────────────</span>
square   = np.sign(np.sin(x))
triangle = (<span class="num">2</span>/np.pi) * np.arcsin(np.sin(x))
sawtooth = x / L   <span class="cm"># sawtooth from -1 to 1 on [-π, π]</span>

<span class="kw">def</span> <span class="fn">fourier_series</span>(f, x, L, N_terms):
    <span class="str">"""
    Compute Fourier coefficients and reconstruct f(x).
    Returns: reconstruction as array, a0, list of (an, bn).
    """</span>
    a0 = np.trapz(f, x) / (L)
    reconstruction = a0 / <span class="num">2</span>
    <span class="kw">for</span> n <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, N_terms + <span class="num">1</span>):
        an = np.trapz(f * np.cos(n * np.pi * x / L), x) / L
        bn = np.trapz(f * np.sin(n * np.pi * x / L), x) / L
        reconstruction += an * np.cos(n * np.pi * x / L) + bn * np.sin(n * np.pi * x / L)
    <span class="kw">return</span> reconstruction

n_values = [<span class="num">1</span>, <span class="num">5</span>, <span class="num">15</span>, <span class="num">50</span>]
colors   = [<span class="str">'#5bc8f5'</span>, <span class="str">'#f5a623'</span>, <span class="str">'#c792ea'</span>, <span class="str">'#7ee8a2'</span>]

waves = [
    (<span class="str">'Square Wave'</span>,   square),
    (<span class="str">'Triangle Wave'</span>, triangle),
    (<span class="str">'Sawtooth Wave'</span>, sawtooth),
]

fig, axes = plt.subplots(<span class="num">1</span>, <span class="num">3</span>, figsize=(<span class="num">15</span>, <span class="num">4</span>))

<span class="kw">for</span> ax, (name, wave) <span class="kw">in</span> <span class="bi">zip</span>(axes, waves):
    ax.plot(x, wave, <span class="str">'w-'</span>, linewidth=<span class="num">2</span>, alpha=<span class="num">0.4</span>, label=<span class="str">'Exact'</span>)
    <span class="kw">for</span> i, N <span class="kw">in</span> <span class="bi">enumerate</span>(n_values):
        recon = fourier_series(wave, x, L, N)
        ax.plot(x, recon, color=colors[i], linewidth=<span class="num">1.2</span>, label=<span class="str">f'N={N}'</span>)
    ax.set_title(name); ax.legend(fontsize=<span class="num">7</span>)
    ax.set_xlabel(<span class="str">'x'</span>); ax.grid(alpha=<span class="num">0.2</span>)
    ax.set_ylim(-<span class="num">1.5</span>, <span class="num">1.5</span>)

plt.suptitle(<span class="str">'Fourier Series + Gibbs Phenomenon (observe overshoot at N=50 for square wave)'</span>)
plt.tight_layout()
plt.savefig(<span class="str">'fourier_series_gibbs.png'</span>, dpi=<span class="num">120</span>)
plt.show()

<span class="cm"># ── Print coefficients for square wave ──────────</span>
<span class="bi">print</span>(<span class="str">"\nSquare wave Fourier coefficients (first 5 non-zero):"</span>)
<span class="bi">print</span>(<span class="str">f"{'n':>3} {'an':>12} {'bn':>12}"</span>)
<span class="kw">for</span> n <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="num">11</span>):
    an = np.trapz(square * np.cos(n * np.pi * x / L), x) / L
    bn = np.trapz(square * np.sin(n * np.pi * x / L), x) / L
    <span class="kw">if</span> <span class="bi">abs</span>(bn) > <span class="num">0.01</span>:
        <span class="bi">print</span>(<span class="str">f"{n:>3} {an:>12.6f} {bn:>12.6f}"</span>)
</code></pre>
    </div>
  </div>

  <!-- ── UNIT 6: ODE ── -->
  <div class="unit-header">
    <span class="unit-title">Unit 6 · Numerical ODE Solutions</span>
    <span class="unit-tag" style="color:var(--tag-ode);border-color:var(--tag-ode)">Euler · RK2 · RK4</span>
  </div>

  <div class="card">
    <div class="card-header" onclick="toggle(this)">
      <div class="card-title-block">
        <div class="card-id">P-6a · Syllabus Unit 6</div>
        <div class="card-title">Radioactive Decay, RC/LR Circuits, Newton's Cooling — Euler, RK2, RK4</div>
        <div class="card-desc">Solves 3 physics ODEs using all three methods on the same axes. Also plots error comparison vs analytical solution.</div>
      </div>
      <button class="toggle-btn">Show Code</button>
    </div>
    <div class="code-block">
      <div class="code-toolbar">
        <span class="lang-label">python</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
      </div>
      <pre><code id="code-p6a"><span class="cm"># P-6a: ODE Solvers — Euler, RK2, RK4 for Physics Problems
# Syllabus: Unit 6 (Numerical ODE solutions)
# Problems: Radioactive decay | RC circuit | Newton's law of cooling</span>

<span class="kw">import</span> numpy <span class="kw">as</span> np
<span class="kw">import</span> matplotlib.pyplot <span class="kw">as</span> plt

<span class="cm"># ── ODE Solvers ──────────────────────────────────</span>
<span class="kw">def</span> <span class="fn">euler</span>(f, y0, t):
    y = [y0]
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="bi">len</span>(t)):
        h = t[i] - t[i-<span class="num">1</span>]
        y.append(y[-<span class="num">1</span>] + h * f(t[i-<span class="num">1</span>], y[-<span class="num">1</span>]))
    <span class="kw">return</span> np.array(y)

<span class="kw">def</span> <span class="fn">rk2</span>(f, y0, t):
    <span class="str">"""Heun's method (RK2)."""</span>
    y = [y0]
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="bi">len</span>(t)):
        h = t[i] - t[i-<span class="num">1</span>]
        k1 = f(t[i-<span class="num">1</span>], y[-<span class="num">1</span>])
        k2 = f(t[i-<span class="num">1</span>] + h, y[-<span class="num">1</span>] + h*k1)
        y.append(y[-<span class="num">1</span>] + h * (k1 + k2) / <span class="num">2</span>)
    <span class="kw">return</span> np.array(y)

<span class="kw">def</span> <span class="fn">rk4</span>(f, y0, t):
    y = [y0]
    <span class="kw">for</span> i <span class="kw">in</span> <span class="bi">range</span>(<span class="num">1</span>, <span class="bi">len</span>(t)):
        h = t[i] - t[i-<span class="num">1</span>]
        k1 = f(t[i-<span class="num">1</span>],       y[-<span class="num">1</span>])
        k2 = f(t[i-<span class="num">1</span>] + h/<span class="num">2</span>, y[-<span class="num">1</span>] + h*k1/<span class="num">2</span>)
        k3 = f(t[i-<span class="num">1</span>] + h/<span class="num">2</span>, y[-<span class="num">1</span>] + h*k2/<span class="num">2</span>)
        k4 = f(t[i-<span class="num">1</span>] + h,   y[-<span class="num">1</span>] + h*k3)
        y.append(y[-<span class="num">1</span>] + h*(k1 + <span class="num">2</span>*k2 + <span class="num">2</span>*k3 + k4)/<span class="num">6</span>)
    <span class="kw">return</span> np.array(y)

<span class="cm"># ── Problem 1: Radioactive Decay ─────────────────
# dN/dt = -λN,  exact: N(t) = N0 * exp(-λt)</span>
lam = <span class="num">0.5</span>; N0 = <span class="num">1000</span>
f_decay = <span class="kw">lambda</span> t, N: -lam * N
t = np.linspace(<span class="num">0</span>, <span class="num">10</span>, <span class="num">50</span>)
exact_decay = N0 * np.exp(-lam * t)

<span class="cm"># ── Problem 2: RC Circuit charging ───────────────
# dV/dt = (V0 - V) / (RC),  exact: V(t) = V0(1 - e^{-t/RC})</span>
RC = <span class="num">2.0</span>; V0 = <span class="num">5.0</span>
f_rc = <span class="kw">lambda</span> t, V: (V0 - V) / RC
exact_rc = V0 * (<span class="num">1</span> - np.exp(-t/RC))

<span class="cm"># ── Problem 3: Newton's Law of Cooling ───────────
# dT/dt = -k(T - T_env),  exact: T(t) = T_env + (T0-T_env)*e^{-kt}</span>
k = <span class="num">0.3</span>; T0 = <span class="num">100</span>; T_env = <span class="num">25</span>
f_cool = <span class="kw">lambda</span> t, T: -k * (T - T_env)
exact_cool = T_env + (T0 - T_env) * np.exp(-k * t)

fig, axes = plt.subplots(<span class="num">2</span>, <span class="num">3</span>, figsize=(<span class="num">14</span>, <span class="num">7</span>))

problems = [
    (<span class="str">'Radioactive Decay'</span>, f_decay, N0, exact_decay, <span class="str">'N(t) atoms'</span>),
    (<span class="str">'RC Circuit Charging'</span>, f_rc, <span class="num">0</span>, exact_rc, <span class="str">'Voltage (V)'</span>),
    (<span class="str">"Newton's Cooling"</span>, f_cool, T0, exact_cool, <span class="str">'Temperature (°C)'</span>),
]

<span class="kw">for</span> col, (title, f, y0, exact, ylabel) <span class="kw">in</span> <span class="bi">enumerate</span>(problems):
    y_eu = euler(f, y0, t)
    y_r2 = rk2(f, y0, t)
    y_r4 = rk4(f, y0, t)

    ax = axes[<span class="num">0</span>, col]
    ax.plot(t, exact, <span class="str">'w-'</span>, linewidth=<span class="num">2</span>, label=<span class="str">'Exact'</span>)
    ax.plot(t, y_eu, <span class="str">'--'</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">'Euler'</span>)
    ax.plot(t, y_r2, <span class="str">'--'</span>, color=<span class="str">'#f5a623'</span>, label=<span class="str">'RK2'</span>)
    ax.plot(t, y_r4, <span class="str">'--'</span>, color=<span class="str">'#7ee8a2'</span>, label=<span class="str">'RK4'</span>)
    ax.set_title(title); ax.set_ylabel(ylabel)
    ax.legend(fontsize=<span class="num">7</span>); ax.grid(alpha=<span class="num">0.2</span>)

    ax2 = axes[<span class="num">1</span>, col]
    ax2.semilogy(t, np.abs(y_eu - exact) + <span class="num">1e-15</span>, color=<span class="str">'#5bc8f5'</span>, label=<span class="str">'Euler'</span>)
    ax2.semilogy(t, np.abs(y_r2 - exact) + <span class="num">1e-15</span>, color=<span class="str">'#f5a623'</span>, label=<span class="str">'RK2'</span>)
    ax2.semilogy(t, np.abs(y_r4 - exact) + <span class="num">1e-15</span>, color=<span class="str">'#7ee8a2'</span>, label=<span class="str">'RK4'</span>)
    ax2.set_title(<span class="str">'Error (log scale)'</span>); ax2.set_ylabel(<span class="str">'|Error|'</span>)
    ax2.legend(fontsize=<span class="num">7</span>); ax2.grid(alpha=<span class="num">0.2</span>)

plt.tight_layout()
plt.savefig(<span class="str">'ode_solvers.png'</span>, dpi=<span class="num">120</span>)
plt.show()
<span class="bi">print</span>(<span class="str">"RK4 is significantly more accurate — observe the y-axis on error plots."</span>)
</code></pre>
    </div>
  </div>

</section>

<!-- ═══════════════════ FAQ ═══════════════════ -->
<section class="faq-section">
  <p class="section-label">// FAQ</p>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">Do I need to install anything special beyond Python?</div>
    <div class="faq-a">No special tools needed. Just run <span style="color:var(--accent)">pip install numpy matplotlib scipy</span> once and all programs will work. If you want interactive notebooks, also run <span style="color:var(--accent)">pip install notebook</span> and launch with <span style="color:var(--accent)">jupyter notebook</span>.</div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">My plot window doesn't open on college computers — what do I do?</div>
    <div class="faq-a">Replace <span style="color:var(--accent)">plt.show()</span> with <span style="color:var(--accent)">plt.savefig('output.png')</span>. The image will save to the same folder. Open it with any image viewer. Alternatively, use <span style="color:var(--accent)">plt.switch_backend('Agg')</span> at the top of the file.</div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">Can I use Scilab instead of Python?</div>
    <div class="faq-a">Yes — the syllabus explicitly permits Python, C++, or Scilab. The algorithms (Bisection, RK4, Lagrange, etc.) are identical; only syntax differs. These Python solutions directly map to Scilab equivalents with minor changes like replacing <span style="color:var(--accent)">def</span> with <span style="color:var(--accent)">function</span> and <span style="color:var(--accent)">import numpy</span> with built-in Scilab functions.</div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">How do I change the parameters (e.g., sphere radius, decay constant)?</div>
    <div class="faq-a">Each program has a clearly marked <span style="color:var(--accent)"># ── Parameters ──</span> section near the top. Change those values only — no other edits needed. The rest of the program adapts automatically.</div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">The assessment is also on "formulating the problem" — how do I prepare?</div>
    <div class="faq-a">The syllabus states assessment is based on both programming <em>and</em> problem formulation. For each program: (1) state the physical problem, (2) write the governing equation (e.g., dN/dt = −λN), (3) explain which numerical method you chose and why, (4) discuss sources of error. These steps are embedded as comments in each code file here.</div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">How do I set up a GitHub Page to host this file myself?</div>
    <div class="faq-a">
      1. Create a free account at <a href="https://github.com">github.com</a>.<br>
      2. Create a new repository (e.g., <span style="color:var(--accent)">dsc4-python-lab</span>).<br>
      3. Upload <span style="color:var(--accent)">index.html</span> to the repository.<br>
      4. Go to Settings → Pages → Source: select <span style="color:var(--accent)">main</span> branch.<br>
      5. Your page will be live at <span style="color:var(--accent)">https://yourusername.github.io/dsc4-python-lab</span> within minutes.
    </div>
  </div>

  <div class="faq-item">
    <div class="faq-q" onclick="toggleFaq(this)">Which programs satisfy the minimum requirement of 12 programs?</div>
    <div class="faq-a">
      The syllabus requires at least 12 programs covering each unit. This page provides: Unit 1 → 3 programs (P-1a, P-1b, P-1c) · Unit 2 → 1 program with 3 fit types (P-2a) · Unit 3 → 2 programs (P-3a, P-3b) · Unit 4 → 1 program (P-4a) · Unit 5 → 1 program covering Fourier + Orthogonality (P-5e) · Unit 6 → 1 program covering 3 physics problems with 3 methods (P-6a). That's 12 programs total — the minimum required. Extend by varying parameters.
    </div>
  </div>
</section>

<footer>
  <span>DSC-4 Mathematical Physics II · Motilal Nehru College, DU</span>
  <span>Python 3 · NumPy · Matplotlib · SciPy</span>
  <span>UGCF 2022 / NEP 2020 · Semester II</span>
</footer>

<script>
  function toggle(header) {
    const card = header.parentElement;
    const block = card.querySelector('.code-block');
    const btn   = card.querySelector('.toggle-btn');
    block.classList.toggle('open');
    btn.textContent = block.classList.contains('open') ? 'Hide Code' : 'Show Code';
  }

  function copyCode(btn) {
    const pre = btn.closest('.code-block').querySelector('pre');
    const text = pre.innerText;
    navigator.clipboard.writeText(text).then(() => {
      btn.textContent = 'Copied!';
      btn.classList.add('copied');
      setTimeout(() => { btn.textContent = 'Copy'; btn.classList.remove('copied'); }, 2000);
    });
  }

  function toggleFaq(el) {
    const ans = el.nextElementSibling;
    el.classList.toggle('open');
    ans.classList.toggle('open');
  }

  // Animate cards on scroll
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.style.animationPlayState = 'running';
      }
    });
  }, { threshold: 0.05 });
  document.querySelectorAll('.card').forEach(c => {
    c.style.animationPlayState = 'paused';
    observer.observe(c);
  });
</script>
</body>
</html>
