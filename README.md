# Part 1 – Represent Real Objects as Vectors

## Objective

Before learning vector mathematics, we first need to understand what a vector represents in machine learning.

A computer does not understand concepts such as **student**, **car**, or **house**. It only understands numbers. Therefore, every real-world object must be converted into a collection of numerical values called a **vector**.

A vector is simply an ordered list of numbers describing an object's properties (features).

For example, consider a student with the following characteristics:

* Height = 170 cm
* Weight = 65 kg
* Age = 20 years

This student can be represented as the following vector:

```python
import numpy as np

studentA = np.array([170, 65, 20])

print(studentA)
```

Output

```text
[170  65  20]
```

Each value in the vector represents one feature:

* 170 → Height
* 65 → Weight
* 20 → Age

Instead of remembering the student as a person, the computer remembers the numerical vector:

```text
[170, 65, 20]
```

Machine learning algorithms perform calculations on these vectors rather than on the real-world objects themselves.

## Why is this important?

Everything in machine learning can be represented as a vector.

| Object       | Vector Representation           |
| ------------ | ------------------------------- |
| Student      | `[height, weight, age]`         |
| House        | `[bedrooms, area, price]`       |
| Car          | `[engine size, mileage, price]` |
| Movie        | `[rating, duration, year]`      |
| DNA Sequence | Numerical encoding              |
| Word         | Embedding vector                |
| Image        | Pixel values                    |

This idea forms the foundation of machine learning, computer vision, natural language processing, and bioinformatics.

In the next section, we will create a dataset containing multiple students and visualize them using Python.
