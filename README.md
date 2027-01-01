# Polina Klimova

I study Applied Physics and Mathematics at the Moscow Institute of Physics and Technology (MIPT). I’m interested in how machine learning can help us interpret physiological signals, especially when sensors disagree.

## Comparing heart rate measurements during sleep

**When can we reliably compare heart rates from two wearable sensors?** Our team studies this question using optical pulse recordings (PPG) and electrocardiograms (ECG) collected during sleep.

I wrote Python code to find intervals when both signals are available within a recorded sleep window. Missing motion data can look like stillness, so I require readings from two accelerometers and a gyroscope before marking an interval as quiet. I also worked on a viewer to check those decisions against the recordings.

[Signal selection code](https://github.com/oSSh1/PPGvsECG_project/blob/main/analysis/common/marking/common_mask.py) · [Interactive viewer](https://github.com/oSSh1/PPGvsECG_project/blob/main/analysis/common/marking/mask_viewer.py) · [My contributions](https://github.com/oSSh1/PPGvsECG_project/commits/main/?author=Polinchik22)

## Selected projects

| Project | What to look for |
| :--- | :--- |
| [NYC ride data](https://github.com/Polinchik22/nyc-trip-analysis) · Python, DuckDB | Of 327 million trips, 1.19% had a negative wait or a wait over two hours. I also [compared shared rides](https://github.com/abookvv/TLC-Trip-Record-Dat/blob/main/shared_rides_analysis.ipynb) for Uber and Lyft in a team analysis. |
| [Telecom Trendwatcher](https://github.com/Polinchik22/telecom_trendwatcher_bot) · Python, SQLite | A Telegram bot that follows multilingual news feeds. Keyword rules tag incoming articles, and a language model classifies stories those rules miss. |
| [Assembler and virtual machine](https://github.com/Polinchik22/Processor) · C++ | A short program shows how the assembler encodes instructions and the virtual machine executes them using registers and a [dynamic stack](https://github.com/Polinchik22/Stack_t). |
| [Quadratic equation solver](https://github.com/Polinchik22/Squaring) · C++, raylib | Nine reference cases check the expected roots. A second test generates 100 equations and substitutes the computed roots back into them. |
