| Method | ATE RMSE [m] | RPE trans [m] | RPE rot [deg] | Fail | Inliers | Time [ms] | FPS |
|---|---|---|---|---|---|---|---|
| Dense ORB+SGBM, OpenCV-LM | 0.095 | 0.0091 | 0.095 | 0 | 663 | 31.1 | 32.2 |
| Dense ORB+SGBM, our LM (left only) | 0.137 | 0.0089 | 0.094 | 0 | 664 | 36.3 | 27.5 |
| Dense SIFT+SGBM, our LM (left only) | 0.049 | 0.0031 | 0.031 | 0 | 596 | 67.1 | 14.9 |
| Sparse f2f, PnP only | 0.078 | 0.0011 | 0.012 | 0 | 836 | 30.2 | 33.1 |
| Sparse f2f, OpenCV-LM | 0.074 | 0.0011 | 0.012 | 0 | 839 | 29.6 | 33.8 |
| Sparse f2f, rig-LM | 0.084 | 0.0011 | 0.012 | 0 | 837 | 29.4 | 34.0 |
| Sparse birth anchors, rig-LM | 0.080 | 0.0015 | 0.016 | 0 | 689 | 32.2 | 31.0 |
| Sparse fused anchors, OpenCV-LM | 0.108 | 0.0013 | 0.013 | 0 | 746 | 23.8 | 41.9 |
| Sparse fused anchors, rig-LM (proposed) | 0.052 | 0.0011 | 0.013 | 0 | 748 | 30.1 | 33.2 |
