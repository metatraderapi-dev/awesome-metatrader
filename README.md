# Awesome MetaTrader

> A curated list of documentation, libraries, bridges, backtesting tools, APIs and communities for developers who build on MetaTrader 4 and MetaTrader 5.

MetaTrader is a trademark of MetaQuotes Ltd. This list is community-maintained and not affiliated with MetaQuotes or with any project listed. Inclusion is not an endorsement; check licenses and terms before you use anything with real money.

## Contents

- [Official documentation](#official-documentation)
- [Python libraries](#python-libraries)
- [Bridges and messaging](#bridges-and-messaging)
- [MQL libraries and frameworks](#mql-libraries-and-frameworks)
- [Open-source Expert Advisors and tools](#open-source-expert-advisors-and-tools)
- [Backtesting and research](#backtesting-and-research)
- [Historical market data](#historical-market-data)
- [Running MetaTrader in containers](#running-metatrader-in-containers)
- [Editor tooling](#editor-tooling)
- [AI and LLM integration](#ai-and-llm-integration)
- [Hosted and commercial APIs](#hosted-and-commercial-apis)
- [Tutorials](#tutorials)
- [Communities](#communities)
- [Related lists](#related-lists)

## Official documentation

- [MQL5 Reference](https://www.mql5.com/en/docs) - Language and standard library reference for MQL5 (MetaTrader 5).
- [MQL4 Reference](https://docs.mql4.com/) - Language reference for MQL4 (MetaTrader 4).
- [MQL5 Programming for Traders](https://www.mql5.com/en/book) - Free official book on MQL5, from language basics to trading applications.
- [Neural Networks in Algorithmic Trading](https://www.mql5.com/en/neurobook) - Free official book on machine learning with MQL5.
- [Python Integration (MetaTrader5 package)](https://www.mql5.com/en/docs/python_metatrader5) - Official docs of the `MetaTrader5` Python package: connecting, market data, orders, history.
- [MetaTrader5 on PyPI](https://pypi.org/project/MetaTrader5/) - The official Python package by MetaQuotes (Windows, talks to a locally installed MetaTrader 5).
- [MetaTrader 5 Help](https://www.metatrader5.com/en/terminal/help) - User guide of the MetaTrader 5 platform.
- [MetaTrader 4 Help](https://www.metatrader4.com/en/trading-platform/help) - User guide of the MetaTrader 4 platform.
- [MetaEditor Help](https://www.metatrader5.com/en/metaeditor/help) - The MQL IDE: compiling, debugging, profiling.
- [Strategy Testing](https://www.metatrader5.com/en/terminal/help/algotrading/testing) - How the MetaTrader 5 Strategy Tester works: modelling modes, optimization, forward testing.
- [MQL5 Cloud Network](https://cloud.mql5.com/) - Distributed computing network for running Strategy Tester optimizations.

## Python libraries

- [mt5linux](https://github.com/lucas-campagna/mt5linux) - Use the official `MetaTrader5` package from Linux Python via Wine and RPyC.
- [MQPy](https://github.com/Joaopeuko/Mql5-Python-Integration) - Library for writing MetaTrader 5 Expert Advisors in Python on top of the official package.
- [aiomql](https://github.com/Ichinga-Samuel/aiomql) - Asynchronous MetaTrader 5 library and bot framework with strategies, risk management and session handling.

## Bridges and messaging

- [mql-zmq](https://github.com/dingmaotu/mql-zmq) - ZeroMQ binding for MQL (32-bit MT4 and 64-bit MT5).
- [DWX ZeroMQ Connector](https://github.com/darwinex/dwx-zeromq-connector) - Python 3 wrapper and MetaTrader bridge EA over ZeroMQ, by Darwinex. Last updated 2022.
- [DWX Connect](https://github.com/darwinex/dwxconnect) - File-based bridge between MT4/MT5 and strategies in any language, by Darwinex.
- [mtapi](https://github.com/vdemydiuk/mtapi) - .NET API for MT4 and MT5 through a bridge EA.
- [mt4-websockets](https://github.com/mikha-dev/mt4-websockets) - Turns MT4/MT5 into a WebSocket client.

## MQL libraries and frameworks

- [mql4-lib](https://github.com/dingmaotu/mql4-lib) - Foundation library for MQL4/MQL5: collections, events, and utilities for larger projects.
- [EA31337 Framework](https://github.com/EA31337/EA31337-classes) - MQL library for writing Expert Advisors, indicators and scripts for MT4 and MT5.
- [mt4-mql-framework](https://github.com/rosasurfer/mt4-mql-framework) - MQL4 application framework for MetaTrader 4.
- [JAson](https://github.com/vivazzi/JAson) - JSON serialization and deserialization for MQL4/MQL5.

## Open-source Expert Advisors and tools

- [EA31337 Libre](https://github.com/EA31337/EA31337-Libre) - Free, open-source multi-strategy trading robot for MT4/MT5 (GPL-3.0).
- [geraked/metatrader5](https://github.com/geraked/metatrader5) - Open-source MQL5 Expert Advisors with published backtest reports.
- [Position Sizer](https://github.com/EarnForex/PositionSizer) - EA for MT4/MT5 that calculates position size from risk and can place the trade.

## Backtesting and research

- [Strategy Tester](https://www.metatrader5.com/en/automated-trading/strategy-tester) - Overview of the built-in MetaTrader 5 multi-currency tester.
- [gym-mtsim](https://github.com/AminHP/gym-mtsim) - MetaTrader 5 simulator and OpenAI Gym environment for reinforcement learning and backtesting.
- [backtesting.py](https://github.com/kernc/backtesting.py) - Lightweight Python backtesting library.
- [backtrader](https://github.com/mementum/backtrader) - Event-driven Python backtesting and trading framework.
- [vectorbt](https://github.com/polakowo/vectorbt) - Vectorized Python backtesting for testing many parameter sets quickly.
- [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) - Event-driven trading engine (Rust core, Python API) for backtesting and live trading.
- [Lean](https://github.com/QuantConnect/Lean) - QuantConnect's open-source algorithmic trading engine (C#, Python).

## Historical market data

- [dukascopy-node](https://github.com/Leo4815162342/dukascopy-node) - CLI and Node.js library to download historical tick and bar data from Dukascopy.
- [duka](https://github.com/giuse88/duka) - Python downloader for Dukascopy historical data. Last updated 2019.
- [Forex Tick Data guide](https://eareview.net/tick-data) - Guide to free historical tick data and its use for MT4 backtesting.

## Running MetaTrader in containers

- [MetaTrader5-Docker](https://github.com/gmag11/MetaTrader5-Docker) - Docker image that runs MetaTrader 5 under Wine with a web VNC.
- [ejtraderLabs/Metatrader5-Docker](https://github.com/ejtraderLabs/Metatrader5-Docker) - Alpine-based MetaTrader 5 image with Wine, VNC, Python and pyzmq.
- [headless-metatrader4](https://github.com/nevmerzhitsky/headless-metatrader4) - Docker image for running MetaTrader 4 with an EA or script. Last updated 2019.

## Editor tooling

- [MQL Tools](https://marketplace.visualstudio.com/items?itemName=L-I-V.mql-tools) - VS Code extension for MQL: syntax check, compiling via MetaEditor, help lookup ([source](https://github.com/L-I-V/MQL-Tools)).

## AI and LLM integration

- [MetaTrader MCP Server](https://github.com/ariadng/metatrader-mcp-server) - Model Context Protocol server that lets AI assistants read and trade MetaTrader 5 accounts.

## Hosted and commercial APIs

Services that run the MetaTrader connection for you and expose it as an API. Listed alphabetically; compare features, latency, pricing and terms yourself.

- [FxSocket](https://fxsocket.com/) - REST and WebSocket API for MT4/MT5.
- [MetaApi](https://metaapi.cloud/) - Cloud REST and WebSocket API for MT4/MT5, with CopyFactory copy trading. SDKs: [Python](https://github.com/metaapi/metaapi-python-sdk), [JavaScript](https://github.com/metaapi/metaapi-javascript-sdk).
- [MetaRPC](https://mrpc.pro/) - Cloud REST and gRPC APIs for MT4 and MT5 (also cTrader and TradeLocker).
- [MetaTrader API (metatraderapi.net)](https://www.metatraderapi.net/) - Hosted REST and WebSocket API for MT4/MT5 accounts, with SDKs for [Python](https://github.com/metatraderapi-dev/metatraderapi-python), [Node.js](https://github.com/metatraderapi-dev/metatraderapi-node) and [Java](https://github.com/metatraderapi-dev/metatraderapi-java).
- [MTsocketAPI](https://www.mtsocketapi.com/) - MT4/MT5 API usable as an Expert Advisor with REST and WebSockets or as a native SDK.
- [TradeCopierAPI](https://tradecopierapi.com/) - Cloud REST API that copies trades between MT4/MT5 accounts and turns Telegram messages and TradingView alerts into orders, with a test mode on sample accounts. SDKs: [Python](https://github.com/iamkazi2050/tradecopierapi-sdk/tree/main/python), [Node.js](https://github.com/iamkazi2050/tradecopierapi-sdk/tree/main/node).

## Tutorials

- [Step-By-Step Guide to writing an Expert Advisor in MQL5 for Beginners](https://www.mql5.com/en/articles/100) - Classic introductory MQL5 article.
- [MetaTrader 5 and Python integration: receiving and sending data](https://www.mql5.com/en/articles/5691) - MQL5 article on exchanging data between MetaTrader 5 and Python.
- [MQL5 Articles](https://www.mql5.com/en/articles) - Thousands of articles on MQL4/MQL5 programming, testing and integration.
- [MQL5 Code Base](https://www.mql5.com/en/code) - Free source code of indicators, EAs and libraries for MT4 and MT5.

## Communities

- [MQL5 Forum](https://www.mql5.com/en/forum) - The official forum for MQL5 and MetaTrader 5 development.
- [MQL4 and MetaTrader 4 forum](https://www.mql5.com/en/forum/mql4) - Official forum section for MQL4.
- [Stack Overflow: mql5](https://stackoverflow.com/questions/tagged/mql5) - Q&A tagged `mql5`.
- [Stack Overflow: mql4](https://stackoverflow.com/questions/tagged/mql4) - Q&A tagged `mql4`.
- [Stack Overflow: metatrader5](https://stackoverflow.com/questions/tagged/metatrader5) - Q&A tagged `metatrader5`, including the Python package.

## Related lists

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Libraries and resources for quantitative finance.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
