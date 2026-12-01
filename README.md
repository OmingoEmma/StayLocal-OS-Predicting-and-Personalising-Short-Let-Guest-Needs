# StayLocal OS
Predicting and personalising short-let guest needs to improve guest experience
and create ancillary revenue for short-let operators.

## Business Problem
Short-let operators receive repetitive guest questions and miss opportunities
to offer useful services such as airport transfers, early check-in, late
checkout, restaurant reservations, and local experiences.

## Objective
Predict the services and local recommendations each guest is most likely to
value, then generate a personalised pre-arrival plan.

## Data
- Public Airbnb listing and review data
- Synthetic/anonymised booking and guest-preference data
- External context: weather, events, transport and opening hours

## Approach
1. Define guest-intent labels
2. Clean and join booking, property, and preference data
3. Conduct exploratory analysis
4. Engineer features: lead time, party size, arrival day, price, amenities,
   neighbourhood, weather, and event proximity
5. Train baseline and comparison models
6. Evaluate with business-relevant metrics
7. Build a recommendation and dashboard prototype

## Results
- Model performance metrics
- Most important drivers of guest needs
- Expected revenue uplift per booking
- Example personalised guest plan

## Business Impact
This can reduce repetitive host communication and help operators earn
commission from relevant, high-intent guest services.

## Limitations
- Synthetic/anonymised data may not fully represent real guest behaviour
- Recommendations require live availability and partner integrations
- Predictions should support, not replace, host judgement

## How to Run
Instructions, environment setup, commands, and expected outputs.

## Future Work
- Connect to property-management and booking-platform APIs
- Add live transport and restaurant availability
- Run A/B tests on recommendations and upsells
