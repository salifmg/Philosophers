<h1 align="center">
  PHILOSOPSHERS
</h1>

The dining philosophers problem illustrates synchronization challenges.
Multiple philosophers sits at a round table with a bowl of spaghetti in the center and forks between each philosopher.\
They must coordinate to eat, think, and sleep without starving.

## Usage
### Requirements
- GCC compiler
- Make
- A Unix-based operating system

### Instructions
**1. Compiling**
```shell
$ git clone https://github.com/salifmg/philosophers.git
$ cd philosophers
$ make
```

**2. Running**
```shell
$ ./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```
*[number_of_times_each_philosopher_must_eat]* parameter isn't obligatory

#### Example

```shell
# Test with 4 philosophers
$ ./philo 4 410 200 200

# Test with a set number of meals
$ ./philo 5 800 200 200 7
```
## Features
| Feature | Description |
|---------|-------------|
| Thread Management | Each philosopher is represented by a thread |
| Mutex Implementation | Forks are protected by mutexes to prevent race conditions |
| Death Detection | Monitors philosopher status to detect starvation |
| State Management | Handles eating, sleeping, and thinking states |
| Resource Sharing | Manages fork allocation between philosophers |

## Implementation Details
- Written in C
- Follows 42 School's Norm
- Thread-safe printing mechanism
- Optimized fork distribution algorithm
- Deadlock prevention system

## Error Management
- Handles invalid arguments and input validation
- Manages thread creation failures
- Proper mutex initialization and cleanup
- Memory leak prevention
- Graceful program termination



