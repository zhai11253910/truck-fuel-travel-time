# Heavy-truck fuel consumption under travel-time constraints

Technical supplement to *Context-Relative Driving Style and Heavy-Truck Fuel Use under Travel-Time Constraints*, Q. Liu, Y. Zhai, J. Hong and Y. Tian.

[Technical archive](./Supplementary_Technical_Inputs.zip) · [SHA-256 checksum](./SHA256SUMS.txt) · [Citation metadata](./CITATION.cff)

The ZIP file matches the technical supplement supplied with the manuscript. It contains derived inputs, verification code, 12 unit tests and an internal manifest covering 93 files. File paths and commands below are relative to the extracted archive. The checks start from derived inputs. Raw fleet telemetry and the fitted driving-style estimator are excluded.

## Reproduce the results

Extract the archive. In a clean Python 3.12 environment, run these commands from the extracted directory.

    python -m pip install -r requirements.txt
    python -m unittest -v
    python verify.py

The tests cover distance and peak-speed constraints, OP and TM reconstruction, the Mack grid fuel-cut handling and cluster-robust regression from trip cross-products. The verifier reads the supplied inputs and prints the results without overwriting the reference tables. A failed verification returns a nonzero exit code. After dependency installation no network connection or external solver is needed.

| Command | Scope | Expected result |
| --- | --- | --- |
| python verify.py files | SHA-256 integrity | Every listed file matches |
| python verify.py fleet | Sections 5.2 and 5.5, Tables S15, S23 and S24 | Aligned 120-s estimates and interaction tests for both maps |
| python verify.py scores | Tables S17 and S17a | Cross-source R², score slopes and paired bootstrap intervals |
| python verify.py fixed | Table S22 | Kinematics and map coverage of six CHTC-HT profiles |
| python verify.py coverage | Table S18a | Screening counts, observed intensity and common-window grade comparisons |
| python verify.py external | Tables S18, S18b and S18c | Engine signals and screened replay |
| python verify.py torque | Table S25 and fixed-schedule diagnostics | 1,944 paired cases and 12 CHTC-HT cases |
| python verify.py joint | Figure 9 and Tables S27–S29 | 486 settings per cycle, 58 retained on both cycles |
| python verify.py deadline | Section S15 and Table S30 | 580 additional fuel comparisons at the original deadlines |
| python verify.py sensitivity | Section S16 | Operating lines and 22-profile screens |

Each command checks integrity first. To run a calculation separately, use `check_fixed_task.py`, `check_full_load.py` or `verify_screened.py`. The numerical routines are in `truckfuel/`. Paths are relative to the package. `SHA256SUMS.txt` excludes itself.

## Interpretation

The paired comparison uses the original cycle, a smoother profile (OP) and an equal-duration speed-scaled reference (TM). In the separate cycle screens, 78 settings on WHVC and 81 on CSHVC pass both VECTO checks. The Mack proxy excludes requests below 650 r/min. These counts concern the three trajectories on one cycle at a time.

The joint screen adds capped 95%, 105% and 110% duration profiles. It evaluates all six profiles per setting on each cycle. Each of the 58 retained settings passes on all twelve trajectories. All have a mass of 15.7 t and use the economy operating line. The full-load screen assesses steady-state torque only.

Fuel changes are relative to the original cycle at each setting. `contrast_pp` is the change for OP minus the change for matched TM. A negative value means lower OP fuel consumption. The corresponding extra saving in the text has the opposite sign. The bars in Figure 9 span the minimum and maximum across settings.

| Cycle | Mean OP change | Mean TM change | Mean difference |
| --- | ---: | ---: | ---: |
| WHVC | −13.78% | −11.51% | −2.27 pp |
| CSHVC | −14.09% | −10.24% | −3.85 pp |

## Sources and scope

- [External truck records](https://doi.org/10.15483/1959993)
- [European Commission VECTO project](https://code.europa.eu/vecto/vecto)
- [Mack engine model source](https://doi.org/10.4271/03-13-04-0037)

See the enclosed README for definitions, source details, optional analyses and figure dependencies. Third-party inputs remain subject to their source terms.

