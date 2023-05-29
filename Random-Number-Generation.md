There are countless ways to generate a random number, but to have all of them in CorsixTH would just be a nightmare. CorsixTH has 4 methods (including 1 to launch) to generate a psuedo-random number*. What one you should use depends on your use case.\
<sup>*For clarity, this page will use random/psuedo-random interchangeably, because computers aren't ever truly random :(</sup>

## `math.random()` - Lua's own generator
This function is part of Lua's standard math library. You can use it in three styles:
| Format | Explanation |
| ------ | ----------- |
| `math.random()` | Generates a random number between 0 and 1 |
| `math.random(upper)` | Generates a random integer between 1 and the `upper` value |
| `math.random(lower, upper)` | Generates a random integer between the `lower` and `upper` values |

## `math.n_random(mean, variance)` - Random number using Normal distribution
This function is good for where you want a random number around a `mean` with a defined `variance`. Specifically, we use a Box-Muller transformation as part of the number generation. Outputs can generate outside the variance given and may even give negative numbers. You should only use this function if a negative output doesn't matter (or that's what you want). Additionally, larger variance will affect the distribution of outputted numbers.

## `math.p_random(mean)` - Random integer using a Poisson distribution (Integer distribution) (Not yet launched)
This function will output a random integer based around the given `mean` value. A Poisson distribution best fits events happening that are independent of each other (e.g. calls per hour at a call centre). Outputs will always be positive integers. The larger the mean, the more likely range of possible outputs. See also at https://en.wikipedia.org/wiki/Poisson_distribution (note that link uses rate rather than mean).

## `math.t_random(a, c, b)` - Random number using Triangular distribution
The function generates a random number between a lower (`a`) and upper (`b`) value, weighted around a mean (`c`). Triangular distributions are useful where there may be limited data. However, in our use case this means that the possible range of values is more controlled. It is a good general-use generator where the chance of extreme variability to the output isn't desired.