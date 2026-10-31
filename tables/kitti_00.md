| Method | ATE RMSE [m] | RPE trans [m] | RPE rot [deg] | t_rel [%] | r_rel [deg/100m] | Fail | Inliers | Time [ms] | FPS |
|---|---|---|---|---|---|---|---|---|---|
| Dense ORB+SGBM, OpenCV-LM | 10.955 | 0.0512 | 0.151 | 1.87 | 0.879 | 0 | 252 | 44.0 | 22.7 |
| Dense ORB+SGBM, our LM (left only) | 8.972 | 0.0493 | 0.148 | 1.73 | 0.791 | 0 | 252 | 49.0 | 20.4 |
| Dense SIFT+SGBM, our LM (left only) | 10.359 | 0.0293 | 0.113 | 1.41 | 0.518 | 0 | 325 | 82.9 | 12.1 |
| Sparse f2f, PnP only | 29.734 | 0.0263 | 0.112 | 2.65 | 1.056 | 0 | 548 | 70.8 | 14.1 |
| Sparse f2f, OpenCV-LM | 30.040 | 0.0263 | 0.112 | 2.68 | 1.067 | 0 | 548 | 51.7 | 19.3 |
| Sparse f2f, rig-LM | 23.696 | 0.0263 | 0.112 | 2.30 | 0.900 | 0 | 548 | 56.9 | 17.6 |
| Sparse birth anchors, rig-LM | 11.201 | 0.0275 | 0.113 | 1.45 | 0.506 | 0 | 469 | 59.5 | 16.8 |
| Sparse fused anchors, OpenCV-LM | 11.500 | 0.0269 | 0.112 | 1.44 | 0.524 | 0 | 519 | 51.5 | 19.4 |
| Sparse fused anchors, rig-LM (proposed) | 10.381 | 0.0267 | 0.112 | 1.39 | 0.505 | 0 | 521 | 66.3 | 15.1 |
