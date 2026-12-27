# Dhruv Patel - Portfolio

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript. Open index.html in a browser to preview it; there is no build step. Clone the repository with `git clone https://github.com/dcp857/portfolio.git`.

## Featured project: TradeSageAI

TradeSageAI combines stock and cryptocurrency signals with portfolio tracking. Its Random Forest baseline and LSTM model use walk-forward testing on 2,700 daily bars: 1,550 BTC and 1,150 AAPL. The LSTM collapsed to a single class on both assets; a Model Health Detector was built to flag collapsed models. Random Forest reached a 52.6% win rate over 152 BTC trades with a -0.01 Sharpe ratio. Neither model was profitable on daily data without regime filtering and position sizing. Metrics include win rate, Sharpe ratio, and max drawdown.

The project uses Python, Flask, Flask-Login, and a JavaScript frontend. Engineering work includes SRS and SPMP documentation and smoke test suites. It is a demonstration, not financial advice. Repository: https://github.com/dcp857/TradeSageAI. Project docs: https://github.com/dcp857/TradeSageAI/tree/main/docs.

## Astra

Astra is a private AI chat workspace. Its tracked code uses Python FastAPI, Next.js, React, TypeScript, PostgreSQL, and asyncpg. Users register and sign in with individual email/password accounts and have private conversation ownership. It supports OpenAI, Anthropic, and local Ollama, streamed responses, conversation history, and image, document, and sampled-video attachments. Provider API keys stay in the server environment. Repository: https://github.com/dcp857/AstraAI.

## HarborLens

HarborLens is an explainable port-congestion copilot prototype built for the IBM BOB AI Innovation Hackathon at CHARUSAT. It turns a vessel schedule into a 72-hour berth and crane plan, provides explainable risk scoring and scenario simulation, and includes an IBM Bob skill that validates data and writes a cited shift brief. The prototype uses synthetic data on a dependency-free Python server. Dhruv was team lead of a four-member team and a participant eliminated in round one. Repository: https://github.com/dcp857/bob-ai-hackathon-harborlenscrew.

The portfolio social preview image is assets/og-image.png. The resume is assets/Dhruv_Patel_Resume.pdf. Google Fonts load from Google Fonts; system fallbacks are included. Edit colors and layout in styles.css.
