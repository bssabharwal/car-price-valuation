# car-price-valuation
Report: Used Car Price Valuation Analysis
------------------------------------

Methodology: Ridge Regression Analysis

Model Accuracy: 75.8%

Average Error: $5,728 (RMSE)

Key Market Value Drivers
------------------------

The following factors have the most significant impact on the price of the car

1. The two factors which contribute most to the depreciation of the car value is the Year and Odometer taken together, which means the car which is old and have high miles on it. Together we see a combined hit of -7417($) on the price of the car.

2. From this dataset, we see the clear premium for the Diesel engine adding nearly $5700 to the price of the car over standard gasoline models. This also due to the fact that diesel engines are used in more Truck and commercial vehicles which command higher price.

3. We see that the engine size contribute quite a bit towards the price of the car with every step up in the cylinder value like from V4 to V6 adding about $2183 towards the price

4. Alternate Transmissions ($3182) like non-standard transmission like CVT valued higher than standard automatic transmission (-2949)

Feature specific Pricing Adjustments
------------------------------------

Based on the model results, we suggest to take the following figures in the considerations when doing inventory appraisal

1. Drive Type: 4WD/RWD +1134/+813
2. Vehicle Type: Truck/SUV/VAN +1985
3. Branding: Luxury +907
4. Condition: Per Rank +877
5. Title Status: Clean title +1165

Some more Insights
------------------
1. The Vehicle Type (1,985) is more than twice as predictive of price as the Manufacturer (193). This indicates that shoppers are looking for utility (e.g., "I need a truck") rather than brand loyalty (e.g., "I need a Ford").
2. Paint Color (+/-148) has almost negligible impact on the value of a vehicle. Customers value mechanical features more than the aesthetics.
3. The location (State: $347) has a minimal impact on price compared to the vehicle's age and condition, suggesting not much regional impact on the prices of the vehicle.