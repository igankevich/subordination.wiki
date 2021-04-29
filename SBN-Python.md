**SBN-Pyhton** - this is a high-level Python interface to Subordination framework made as an extension of the CPython interpreter.

## Build
- Installation [Guix](https://guix.gnu.org/manual/en/html_node/Installation.html)
- Configuring channels with dependencies
  ```bash
   cp guix/channels.scm $HOME/.config/guix/channels.scm
   guix pull
  ```
- Setting up the environmen
  ```bash
   guix environment -m guix/manifest.scm
  ```
- Preparing and running the build
  ```bash
   meson build
   cd build
   ninja  
  ```

As a result:
- In the folder `build/src/subordination/python` there will be executable file `sbn-python3` - the Python interpreter
- In the folder `build/src/subordination/daemon` there will be executable files `sbnc` and `sbnd` - scheduler services

## Usage
When using *sbn-python3*, the `sbn` library becomes available, which contains the necessary primitives and methods for building the program. The interface, like the original framework, is built on `control objects` (*kernel*) - objects in the programming language that contain the data to be processed and the code to process it. In the `act` method, the task is either evaluated sequentially or divided into subtasks (represented by a different set of control objects using the `upstream` function). In the `react` method, subordinate objects that have finished working (signaled using the `commit` function) are processed by their parent.

Below is an example of a **hello-world program** in SBN-Python (*hello.py*).
```Python
import sbn

class Child(sbn.Kernel):
    def __init__(self, n: int):
        super(Child, self).__init__()
        self.n = n

    def act(self):
        self.answer = "Hello! I am the %i child" % self.n
        sbn.commit(kernel=self, target=sbn.Target.Remote)

class Main(sbn.Kernel):
    def __init__(self, *args, **kwargs):
        super(Main, self).__init__(*args, **kwargs)
        self.number_child = 3
        self.counter = 0

    def act(self):
        for i in range(1, self.number_child + 1):
            sbn.upstream(
		parent=self, child=Child(i), target=sbn.Target.Remote)

    def react(self, k: Child):
        print("Hello, who are you?", k.answer)
        self.counter += 1
        if self.counter == self.number_child:
            sbn.commit(kernel=self, target=sbn.Target.Local)

```
**To run the program**:
- without a scheduler:
  ```bash
  build/src/subordination/python/sbn-python3 hello.py
  ```
- with a scheduler (*minimal version for one node*):
  ```bash
  cd build
  rm -f /tmp/transactions  # removing the state
  pkill sbnd || true       # killing the old process
  # run the scheduler with the configuration
  cat > sbnd.properties << EOF
  network.allowed-interface-addresses=1.2.3.4/24
  transactions.directory=/tmp
  EOF
  ./src/subordination/daemon/sbnd config=$PWD/sbnd.properties &
  sleep 1
  # Run the program
  ./src/subordination/daemon/sbnc ./src/subordination/python/sbn-python3 hello.py
  pkill sbnd # killing the scheduler process
  wait       # waiting for completion
  ```

## Benchmarking
Benchmarking can be performed on the SPBU cluster (address `ant.apmath.spbu.ru`). 

Script  steps:
1. Installing dependencies and building on each nodes;
2. Kill all processes with sbnd, sbnc and sbn-python3 on each node;
3. Running sbnd on each node;
4. Running sbnc with sbn-python3 and program on each node;
5. Collecting and accumulating results.

Failure simulation can be performed by setting an environment variable in the script and calling process termination commands at the appropriate place in the program:
```Python
 if hostname := os.getenv("SBN_TEST_SUPERIOR_FAILURE"):
     if os.uname()[1] == hostname:
          sbn.sleep(100)  # 100 milliseconds
          os.kill(os.getppid(), signal.SIGKILL)
          os.kill(os.getpid(), signal.SIGKILL)
```

Example of the script is available at the [link](https://git.cmmshq.ru/subordination/cps-21-python/blob/master/benchmark_python.sh)

## Example of program
In order to measure performance and test all fault tolerance scenarios, a **batch processing task** was implemented to restore the frequency-directed spectrum of
sea waves and calculate the variance (the area under the spectrum graph).

These tasks are the following. Each station stores recordings of the sea wave frequency spectrum
encoded in five variables. Each record contains the measurement date and discrete spectrum values for each of the frequencies.
Each file contains records of only one of the stations for a period of time equal to one year.

![output-onlinepngtools](https://user-images.githubusercontent.com/32986168/116607347-8afd8580-a93a-11eb-8e4a-a8cc3a79b0c0.png)

The program scans the input directory for files and groups them by year and station number. Data from each of the five files was combined into a single tuple using a separate control object and joined by the measurement date. At the same time, all omissions and duplicates were processed. Then the variance in the child objects was calculated using the formula. After calculating all the variances, the program ended.

![1](https://user-images.githubusercontent.com/32986168/116607305-7d480000-a93a-11eb-82b4-00102a77bdcd.png)

The implementation is available at the [link](https://github.com/igankevich/subordination/blob/dev/src/examples/python/spec.py)

Next, performance testing was performed in various versions. Without failures and with simulating the failure of the node on which the master control object, its copy or subordinate object is located, as well as the failure of all nodes in comparison with the execution of the program without failures. The number of nodes involved in the cluster changed from 1 to 6. The test was repeated 3 times, then the results were averaged. Result below:

![bench_perfomance_failure2](https://user-images.githubusercontent.com/32986168/116607384-9781de00-a93a-11eb-88cf-71fb9062d078.png)
