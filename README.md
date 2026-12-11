# Dimitris Pasias

I’m a mechanical engineer with a PhD who builds applied AI software for engineering decisions. My work combines heat transfer, numerical modelling and machine learning. I’m interested in remote applied AI, scientific machine learning and research software engineering roles.

**[Open my engineering portfolio](https://dimitrispasias57-eng.github.io/EngineeringPortfolio/)** · [Download my industry CV](https://dimitrispasias57-eng.github.io/EngineeringPortfolio/assets/dimitris-pasias-cv.pdf)

Based in Cyprus and open to fully remote salaried roles. The portfolio includes live browser tools, source code, recorded demonstrations and independent-set evaluation results.

## ThermoAI · When does a better forecast improve a cooling decision?

I built a simulator that lets an engineer replay the same data-centre workload under different cooling strategies. A learned correction reduced the 30-minute room-temperature forecast error from 0.431 °C to 0.066 °C across 14 held-out synthetic episodes. To find out whether that translated into lower electricity use, I compared the controller with a conventional rule and counted the energy needed to bring the room and servers back to comparable temperatures. Their mean difference was just 0.009 kWh. That experiment shows why I test the engineering decision as well as the model prediction. [Dashboard and release](https://github.com/dimitrispasias57-eng/ThermoAI/releases/tag/v1.0.2) · [Forecast evaluation](https://github.com/dimitrispasias57-eng/ThermoAI/blob/v1.0.2/docs/technical-report.md) · [Cooling comparison](https://github.com/dimitrispasias57-eng/ThermoAI/blob/v1.0.2/docs/matched-endpoint.md)

## Engineering AI Copilot · When should an assistant ask a question?

I built a local assistant for electrical-energy and cooling calculations. If a user supplies a chiller’s heat output and running time, it asks for the missing efficiency. Once the inputs are complete, Python computes the electricity use and the assistant cites the engineering notes behind it. I tested the full path from an HTTP request through local model inference to a downloadable report with working citations. The demo runs on a CPU using Python, SQLite, FastAPI and Qwen through llama.cpp.

[Try the deterministic Copilot](https://dimitrispasias57-eng.github.io/EngineeringPortfolio/copilot.html) · [Inspect the source](https://github.com/dimitrispasias57-eng/EngineeringAICopilot)

The revised Copilot passed 65 of 70 separately frozen requests, including 33 of 36 supported calculations. [Evaluation and remaining misses](https://github.com/dimitrispasias57-eng/EngineeringAICopilot/blob/main/evaluation_2026_12/RESULTS.md)

## Engineering AI Hub

Run engineering calculations from one workbench. With the revised Copilot, deterministic routing and execution passed all 30 earlier integration cases, up from 29. The optional local model path passed 14. [Try the Hub](https://dimitrispasias57-eng.github.io/EngineeringPortfolio/hub.html) · [Inspect the evaluation](https://github.com/dimitrispasias57-eng/EngineeringAIHub/blob/main/evaluations/career_results.json)
