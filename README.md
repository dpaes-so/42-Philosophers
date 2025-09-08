# 42-Philosophers
I never thought philosophy would be so deadly!

A simulation of the Dining Philosophers problem using threads and mutexes in C.
## 🔨 Features
- Mutexes prevent race conditions  
- Optional meal limit: simulation ends when all philosophers have eaten enough
- Monitor thread to control the simulation
- One thread per philosopher

## 📑 Arguments
- `number_of_philosophers`: number of philosophers (and forks)  
- `time_to_die` (ms): if a philosopher hasn’t eaten within this time, they die  
- `time_to_eat` (ms): time it takes for a philosopher to eat  
- `time_to_sleep` (ms): time a philosopher spends sleeping  
- `number_of_times_each_philosopher_must_eat` (optional): if specified, simulation ends once all philosophers have eaten at least this many times. If not, the simulation stops when a philosopher dies.  

---
## 💻 How to Run
Clone and compile the project, then run a command:
```bash
git clone https://github.com/dpaes-so/42-Philosophers.git
cd 42-Philosophers
make
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
./philo 5 800 200 200 7
./philo 8 410 200 200
