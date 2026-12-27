# Anchor-led slower book

Lead with the anchor book and trade the joint book more slowly: raise ANCHOR_W (0.35 -> 1.6) and ANCHOR_GAMMA (12.2 -> 18), cut OUTER_HEAD_W (0.3 -> 0.2) and anchor DEPTH_BETA (1.5 -> 0.9). Soften the challenger (CHAL_GAMMA 3.5 -> 2.5, FACTOR_PEN 2.0 -> 2.4, DIAG_BETA 2.3 -> 1.6, CORR240_W 0.8 -> 0.64, B_RES_W 0.85 -> 0.95, SP_TILT 5.0 -> 4). Slow execution turnover (FEE_MULT 1.25 -> 0.8, BAND 1.4 -> 4, STEP_DAY 0.88 -> 1). Raise joint-book aversion and reference with a shorter hold (AVERSION 38 -> 50, REFERENCE 55 -> 120, HOLD 67 -> 55). Shrink covariance harder and deepen symmetric depth response (COV_SHRINK 0.25 -> 0.5, SYM_DEPTH_BETA 2.5 -> 10).

Backtest: Sharpe 7.49 vs head 6.70, delta +0.79.
