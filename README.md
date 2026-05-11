# P-1a: Depth of sinking sphere using Bisection Method
# Syllabus: Unit 1 (Root Finding)
# Physics: Archimedes' principle — buoyant force = weight of fluid displaced

import numpy as np

def sphere_equation(h, R, rho_s, rho_f):
    """
    Returns f(h) = volume_submerged * rho_f - volume_sphere * rho_s = 0
    h     : depth submerged (m)
    R     : radius of sphere (m)
    rho_s : density of sphere (kg/m^3)
    rho_f : density of fluid (kg/m^3)
    """
    V_sub = np.pi * h**2 * (R - h/3)   # volume of spherical cap
    V_sphere = (4/3) * np.pi * R**3
    return V_sub * rho_f - V_sphere * rho_s

def bisection(f, a, b, tol=1e-8, max_iter=100):
    """Standard bisection method."""
    if f(a) * f(b) > 0:
        raise ValueError("f(a) and f(b) must have opposite signs")
    for i in range(max_iter):
        mid = (a + b) / 2
        if abs(f(mid)) < tol or (b - a) / 2 < tol:
            return mid, i+1
        if f(a) * f(mid) < 0:
            b = mid
        else:
            a = mid
    return (a + b) / 2, max_iter

# ── Parameters ──────────────────────────────────
R     = 0.1    # radius in metres
rho_s = 600   # sphere density kg/m³ (e.g. wood)
rho_f = 1000  # fluid density kg/m³ (water)

f = lambda h: sphere_equation(h, R, rho_s, rho_f)

depth, iterations = bisection(f, 0.001, 2*R - 0.001)

print(f"Sphere radius       : {R*100:.1f} cm")
print(f"Sphere density      : {rho_s} kg/m³")
print(f"Fluid density       : {rho_f} kg/m³")
print(f"Depth submerged     : {depth*100:.4f} cm")
print(f"Depth / Diameter    : {depth/(2*R):.4f}")
print(f"Iterations needed   : {iterations}")
