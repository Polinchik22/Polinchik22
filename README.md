# Polina Klimova

I study Applied Physics and Mathematics at the Moscow Institute of Physics and Technology (MIPT). I’m interested in how machine learning can help us interpret physiological signals, especially when sensors disagree.

## Comparing heart rate measurements during sleep

In a team project comparing optical pulse recordings (PPG) with electrocardiograms (ECG), I worked on a question that comes before calculating the error between them. **Which parts of a night can we fairly compare?**

I wrote Python code that combines sleep diary entries, signal availability and motion data from two wearable sensors. A missing motion reading could look like a quiet interval, so my code requires readings from all three motion channels before marking a segment as still. I also worked on a viewer for inspecting those decisions against the sensor traces.

[Signal selection code](https://github.com/oSSh1/PPGvsECG_project/blob/main/analysis/common/marking/common_mask.py) · [Interactive viewer](https://github.com/oSSh1/PPGvsECG_project/blob/main/analysis/common/marking/mask_viewer.py) · [My contributions](https://github.com/oSSh1/PPGvsECG_project/commits/main/?author=Polinchik22)

## Selected projects

| Project | What to look for |
| :--- | :--- |
| [NYC ride data](https://github.com/Polinchik22/copy-TLC-Trip-Record-Dat-) · Python, DuckDB | All 327 million records had request and pickup timestamps, yet 1.19% showed a negative wait or a wait over two hours. I also [compared shared rides](https://github.com/abookvv/TLC-Trip-Record-Dat/blob/main/shared_rides_analysis.ipynb) for Uber and Lyft in a team analysis. |
| [Telecom Trendwatcher](https://github.com/Polinchik22/telecom_trendwatcher_bot) · Python, SQLite | A Telegram bot that follows multilingual news feeds. Keyword rules tag incoming articles, and a language model classifies stories those rules miss. |
| [Assembler and virtual machine](https://github.com/Polinchik22/Processor) · C++ | Follow a short program from assembly to bytecode, then watch the virtual machine execute it using four registers and a [dynamic stack](https://github.com/Polinchik22/Stack_t). |
| [Quadratic equation solver](https://github.com/Polinchik22/Squaring) · C++, raylib | Nine reference cases check the expected roots. A second test generates 100 equations and substitutes the computed roots back into them. |
