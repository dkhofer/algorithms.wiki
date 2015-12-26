## Ruby:

> Gothics:algorithms hofer$ ruby benchmark/fibonacci.rb
> Fib(30) Naive: 113.07939399557654
> --------------------
> Fib(30) With cache: 0.01505100226495415
> --------------------
> Fib(30) With matrices: 0.05347600381355733
> --------------------
> Fib(1000) With cache: 0.43973600259050727
> --------------------
> Fib(1000) With matrices: 0.43123800423927605
> --------------------
> Fib(100_000) With cache: 346.02937899762765
> --------------------
> Fib(100_000) With matrices: 6.926048008608632
> --------------------
> Fib(10_000_000) With matrices: 2230.9559089917457


## Crystal:

> Gothics:algorithms hofer$ crystal benchmark/fibonacci.cr --release
> Fib(30) Naive: 0.584
> --------------------
> Fib(30) With cache: 0.047
> --------------------
> Fib(30) With matrices: 0.021
> --------------------
> Fib(1000) With cache: 0.27
> --------------------
> Fib(1000) With matrices: 0.044
> --------------------
> Fib(100_000) With cache: 494.507
> --------------------
> Fib(100_000) With matrices: 10.074
> --------------------
> Fib(10_000_000) With matrices: 2169.99