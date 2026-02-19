# bracket-gen-TRANSFORMER
Back and better than ever baby

Project Description — March Madness Transformer Model

This project aims to build a tournament-aware machine learning system to predict NCAA March Madness outcomes using a small, efficient transformer architecture trained on historical college basketball data.

The model will be pretrained on regular season games to learn team strength, play style, and matchup dynamics, then fine-tuned on NCAA tournament games to emphasize single-elimination behavior, upset likelihood, and round-specific performance. Tournament games will be further emphasized via loss weighting and explicit context tokens (e.g., tournament type, round).

Data will include:

All Division I regular season games (multi-decade)

Conference tournament games

NCAA tournament games

Team-season aggregate statistics

Tournament-only context (seed, round, neutral site, rest, travel, conference)

Matchups will be represented as structured sequences of tokens (team identity, stats, seeds, context) rather than flat feature vectors, allowing attention to model style interactions and contextual importance.

The system will be designed to:

Train efficiently on consumer hardware (laptop / free Colab)

Avoid overfitting despite tournament data scarcity

Generate probabilistic predictions suitable for Monte Carlo bracket simulation

Model performance will be evaluated using tournament accuracy and bracket scoring metrics, prioritizing expected value over perfect prediction. The goal is not to predict regular season games, but to identify which team archetypes consistently succeed in March.
