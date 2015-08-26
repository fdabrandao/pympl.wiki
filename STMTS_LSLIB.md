## Library of reformulations for Lot-sizing problems (LS-LIB)

* [Examples](#examples)
* [Parameters](#parameters)
* [$WW_U{...};](#ww_u)
* [$WW_U_B{...};](#ww_u_b)
* [$WW_U_SC{...};](#ww_u_sc)
* [$WW_U_SCB{...};](#ww_u_scb)
* [$WW_U_LB{...};](#ww_u_lb)
* [$WW_CC{...};](#ww_cc)
* [$WW_CC_B{...};](#ww_cc_b)
* [$LS_U or LS_U1{...};](#ls_u-or-ls_u1)
* [$LS_U2{...};](#ls_u2)
* [$LS_U_B{...};](#ls_u_b)
* [Return to the index](STMTS)

#### Examples

#### Parameters

* `NT`- number of periods;
* `s`- list of size `NT` (s0=0) or `NT+1` with the stock variables for each period;
* `r`- list of size `NT` with the backlog variables for each period;
* `y`- list of size `NT` with the set-up variables for each period;
* `z`- list of size `NT` with the start-up variables for each period;
* `w`- list of size `NT` with the switch-off variables for each period;
* `d`- list of size `NT` with the demand for each period;
* `L`- production lower-bound;
* `C`- production capacity;
* `Tk`- approximation parameter.

For more details please refer to the book Production Planning by Mixed Integer Programming ([Pochet and Wolsey 2006](http://www.springer.com/us/book/9780387299594)).

#### WW_U
Usage: `$WW_U{s, y, d, NT, Tk};`

Description: Basic Wagner-Whitin.

Parameters: see [parameter description](#parameters).

#### WW_U_B
Usage: `$WW_U_B{s, r, y, d, NT, Tk};`

Description: Wagner-Whitin and Backlogging.

Parameters: see [parameter description](#parameters).

#### WW_U_SC
Usage: `$WW_U_SC{s, y, z, d, NT, Tk};`

Description: Wagner-Whitin and Start-up.

Parameters: see [parameter description](#parameters).

#### WW_U_SCB
Usage: `$WW_U_SCB{s, r, y, z, w, d, NT, Tk};`

Description: Wagner-Whitin, Backlogging and Start-up.

Parameters: see [parameter description](#parameters).

#### WW_U_LB
Usage: `$WW_U_LB{s, y, d, L, NT, Tk};`

Description: Wagner-Whitin, Constant Lower Bound.

Parameters: see [parameter description](#parameters).

#### WW_CC
Usage: `$WW_CC{s, y, d, C, NT, Tk};`

Description: Wagner-Whitin, Constant Capacity.

Parameters: see [parameter description](#parameters).

#### WW_CC_B
Usage: `$WW_CC_B{s, r, y, d, C, NT, Tk};`

Description: Wagner-Whitin, Constant Capacity and Backlogging.

Parameters: see [parameter description](#parameters).

#### LS_U or LS_U1
Usage: `$LS_U{s, x, y, d, NT, Tk};` or `LS_U1{s, x, y, d, NT, Tk};`

Description: Multi-commodity formulation for LS-U.

Parameters: see [parameter description](#parameters).

#### LS_U2
Usage: `$LS_U2{s, x, y, d, NT, Tk};`

Description: Shortest path formulation for LS-U.

Parameters: see [parameter description](#parameters).

#### LS_U_B
Usage: `$LS_U_B{s, r, x, y, d, NT, Tk};`

Description: Multi-commodity formulation for LS-U-B.

Parameters: see [parameter description](#parameters).

***
Copyright © Filipe Brandão. All rights reserved.  
E-mail: <fdabrandao@dcc.fc.up.pt>. [[Homepage](http://www.dcc.fc.up.pt/~fdabrandao/)]