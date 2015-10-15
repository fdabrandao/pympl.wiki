## PyMPL Tools

### Solver Wrappers
PyMPL includes several scripts for solving MPS/LP models using different
solvers:

* `scripts/gurobi_wrapper.sh`: Gurobi
* `scripts/cplex_wrapper.sh`: IBM CPLEX
* `scripts/coinor_wrapper.sh`: COIN-OR CBC
* `scripts/glpk_wrapper.sh`: GLPK
* `scripts/scip_wrapper.sh`: SCIP
* `scripts/lpsolve_wrapper.sh`: lp_solve

Usage:

```bash
$ X_wrapper.sh --mps model.mps
$ X_wrapper.sh --lp model.lp
$ X_wrapper.sh --mps model.mps --wsol vars.sol
$ X_wrapper.sh --lp model.lp --wsol vars.sol
```

### Tools

How to import: 

* `from pympl import Tools`.

How to use:

* `output, solution = Tools.script(script_name, model, options=None, verbose=None)`
    * Description: calls VPSolver scripts.
    * Important arguments:
        * `script_name`: wrapper script (e.g., `glpk_wrapper.sh`);
        * `model`: model file (.mps/.lp file name);
        * `options`: parameters to pass to the wrapper.
    * Actions:
        * calls `script_name` to solve a .mps/.lp model;
        * returns the output and a python dictionary `{var:value}` with the solution.
    * Usage examples:
        * `Tools.script(script name, .mps file/MPS object)`;
        * `Tools.script(script name, .lp file/LP object)`.

* `Tools.set_verbose(verbose)`
    * Description: sets the default "verbose" behaviour.
    * Arguments:
        * `verbose`: `True` or `False`.
    * Note: The default behaviour is overridden if the `verbose` argument is set to a value different from `None` in any API call.

### glpkutils
