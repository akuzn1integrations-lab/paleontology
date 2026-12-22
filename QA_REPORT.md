# QA 0.9
180 simulated runs, 20 seeds per strategy/horizon; 29,700 days. Headless engine, approximate cleaning (42 individual damage trials, four paid blocks), no browser. Strategies do not optimize equipment or reject orders. Mean cash / days below 60 / recovery grants:

|Strategy|30|100|365|
|---|---|---|---|
|Museum|107/2/0|34/57/0|32/285/0|
|Orders|75/9/9|72/44/44|84/176/176|
|Sales|48/10/10|53/45/45|98/178/178|

Initial regression 9/11; migration and indefinite board blockage identified. Fixed migration and added manual rejection; revised suite 11/11. Run node tests/regression.cjs. Balance not changed. Next: calibrate damage, income decay, expedition costs; compare optimized policies and browser pointer tests. Visual work deferred.
