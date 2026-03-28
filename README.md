Title: SmartCleaner - An OOP Approach to Data Sanitization

Description:
SmartCleaner is a Python-based utility designed to transform messy raw data into a model-ready format. Unlike linear scripts, this project uses Object-Oriented Programming to create a scalable and maintainable pipeline for data science workflows.

Key Features:

    State Management: The DataSanitizer class maintains the state of the transformation, allowing for "undo" operations and tracking of changes.

    Automated Type Detection: Automatically distinguishes between numerical and categorical features to apply the correct preprocessing logic.

    Robust Error Handling: Custom exception classes to handle incompatible data types during the cleaning process.

Architecture:
The project follows a modular design:

    BaseCleaner (Interface): Defines the blueprint for all cleaning operations.

    NumericalCleaner / CategoricalCleaner: Specialized subclasses that handle specific data types (Inheritance).

    CleanPipeline: A coordinator class that sequences the operations.
