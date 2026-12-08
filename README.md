# Interior Defense: Points Saved per Drive

In partnership with a third-party tracking data provider, I received x-y tracking data and event data for a collegiate men's basketball team's season. I studied interior defense: how two frontcourt players defending together affect the points opponents score on drives, compared with each player defending alone and with neither on the court.

I split defensive possessions into four lineup scenarios, then evaluated drives two ways. First, a Rim Protection Index combining drive deterrence, defensive success rate, turnover rate, and block rate. Second, a Random Forest model trained on baseline drives (neither player on the court) that estimates the points a standard defense would allow given drive location, ball handler speed, and shot clock. Subtracting actual points from expected points gives a Points Saved per Drive metric, and comparing the combined scenario to the better single-player scenario isolates the "synergy" of playing the two together.

An extended version of the model adds paint congestion and nearest-defender distance as features and evaluates each player or pair against a baseline trained on drives from games outside their own, which allows players from other teams' data to be compared on the same footing. Matplotlib charts summarize feature importance and points saved per drive.

This was one part of a team project completed December 2025 to April 2026, in which each of four teammates examined the same question from a different angle. My focus was interior defense.

Please note that for confidentiality reasons, results, internal variable names, IDs, and outcome codes are not disclosed. The code cannot be run as is, but it can be used as a model with another dataset.

## Key Features

* Lineup-scenario splitting from possession-level participation data
* Composite Rim Protection Index built from drive-level defensive metrics
* Expected-points model using a Random Forest Regressor (scikit-learn)
* Points Saved and synergy metrics comparing scenarios against a baseline
* Leave-games-out evaluation with paint congestion and defender proximity features
* Matplotlib charts of feature importance and points saved per drive

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib

## Limitations

* The baseline is trained on lineups without either player, which may not represent a true "standard" defense.
* Fouls are scored as 2 points as a simplification.
* Sample sizes per scenario are small, and no uncertainty estimates are reported.
* In the extended evaluation, the baseline is drives from other games, so differences can partly reflect opponents and teammates rather than the player alone.
* The feature importance chart comes from a single model (the last one trained), not an average across cases.
