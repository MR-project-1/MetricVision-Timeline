| | kitti_00 | | | | | euroc_MH_01_easy | | |
| Method | ATE [m] | t_rel [%] | r_rel [deg/100m] | RPE_t [cm] | ms | ATE [cm] | RPE_t [mm] | ms |
|---|---|---|---|---|---|---|---|---|
| Dense ORB+SGBM, OpenCV-LM | 10.95 | 1.87 | 0.88 | 5.12 | 44 | 9.5 | 9.1 | 31 |
| Dense ORB+SGBM, our LM (left only) | 8.97 | 1.73 | 0.79 | 4.93 | 49 | 13.7 | 8.9 | 36 |
| Dense SIFT+SGBM, our LM (left only) | 10.36 | 1.41 | 0.52 | 2.93 | 83 | 4.9 | 3.1 | 67 |
| Sparse f2f, PnP only | 29.73 | 2.65 | 1.06 | 2.63 | 71 | 7.8 | 1.1 | 30 |
| Sparse f2f, OpenCV-LM | 30.04 | 2.68 | 1.07 | 2.63 | 52 | 7.4 | 1.1 | 30 |
| Sparse f2f, rig-LM | 23.70 | 2.30 | 0.90 | 2.63 | 57 | 8.4 | 1.1 | 29 |
| Sparse birth anchors, rig-LM | 11.20 | 1.45 | 0.51 | 2.75 | 60 | 8.0 | 1.5 | 32 |
| Sparse fused anchors, OpenCV-LM | 11.50 | 1.44 | 0.52 | 2.69 | 52 | 10.8 | 1.3 | 24 |
| Sparse fused anchors, rig-LM (proposed) | 10.38 | 1.39 | 0.50 | 2.67 | 66 | 5.2 | 1.1 | 30 |
