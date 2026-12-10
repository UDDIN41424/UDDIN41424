# Muhammad Shahab Uddin

Electrical engineer in Linz, Austria. BSc Electrical Engineering (UET Peshawar), MSc Artificial Intelligence at JKU Linz in progress.

Since February 2024 I have worked as a site inspector for QMTech Inspect on European HV projects. Before that I installed and commissioned PV systems (GreenWend Energy) and did internships at a WAPDA 132 kV switchyard and an NTDC 132/11 kV substation.

## Power-system studies (Python, pandapower)

- [Short-circuit levels and overcurrent protection](https://github.com/UDDIN41424/electrical-ai-portfolio/tree/main/01-short-circuit-protection): IEC 60909 study on the CIGRE 20 kV benchmark grid. A fixed overcurrent setting stays sensitive (above 5, limit 1.5) when the upstream grid drops from 5000 to 500 MVA.
- [Day-ahead load forecast for Austria](https://github.com/UDDIN41424/electrical-ai-portfolio/tree/main/03-load-forecasting): APG load data 2012–2022. LightGBM has about 45 % lower MAE than the best naive baseline on 2020–2022.
- [LLM + pandapower for relay checks](https://github.com/UDDIN41424/electrical-ai-portfolio/tree/main/05-llm-relay-assistant): a small LLM got the fault current right in 1 of 30 cases alone and 30 of 30 with a pandapower tool.

All studies use benchmark grids or public data. Each folder's README states the method, results and limits.

Planned: harmonics and EN 50160 compliance, transformer fault classification from dissolved gas analysis (IEC 60599).

Tools: Python (pandas, NumPy, pandapower, LightGBM), MATLAB/Simulink, EPLAN Electric P8.
Languages: English C1, German B1.

Contact: [LinkedIn](https://www.linkedin.com/in/engrmuhammadshahab) · k12353348@students.jku.at
