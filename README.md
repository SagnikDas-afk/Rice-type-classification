# Rice Type Classification using PyTorch
This repository contains a Deep Learning project built with PyTorch to classify rice grains into two distinct varieties: Jasmine and Gonen. Using morphological features such as area, perimeter, and eccentricity, the model learns to distinguish between these types

<img width="288" height="175" alt="image" src="https://github.com/user-attachments/assets/0d8747e7-2c4b-41cf-8459-ceb72cda2506" />


📊 Dataset Information
The project uses the riceClassification.csv dataset, which contains 18,185 samples.

Classes: 
1: Jasmine
0: Gonen

<img width="194" height="260" alt="image" src="https://github.com/user-attachments/assets/891a7201-c8e5-4ba9-834e-458e83f843a2" />


Features:
The dataset includes 10 geometric features for each grain:

- Area: Total number of pixels within the boundaries of the rice grain.
- Perimeter: The length of the boundary of the rice grain.
- MajorAxisLength: The distance between the ends of the longest line that can be drawn through the grain.
- MinorAxisLength: The distance between the ends of the shortest line that can be drawn through the grain.
- Eccentricity: Measures how much the shape deviates from being a perfect circle.
- ConvexArea: The area of the smallest convex polygon that encloses the grain.
- EquivDiameter: The diameter of a circle with the same area as the grain.
- Extent: The ratio of the area of the grain to the area of its bounding box.
- Roundness: How close the shape of the rice is to a circle
- AspectRation: The ratio of the Major Axis Length to the Minor Axis Length.
