
The scripting language I implemented uses a recursive evaluator to determine
the value of an expression. This severely limits the possibility of tasks, but I will
integrate the current evaluator with the `asyncdispatch` module to allow for a
builtin that could look like `(after 3000 (echo "It has been 3 seconds"))`.

I have had an idea to allow code to execute in parallel - invent an iterative rather
than recursive strategy for evaluating code. For example, the code `(echo (* 1 1) (* 2 (+ 1 2)))`
is evaluated by recursively calling the `eval` proc on the two arguments to `echo`, then
calling the `echo` builtin. Perhaps the `eval` proc can be re-implemented by calling a
new proc, say `evalIterate` that performs one step of the evaluation repeatedly, until there
is nothing more to evaluate. The drawback I can see with this is a slowdown caused by the
time it would take `evalIterate` to find what needs to be evaled (it would have to traverse
the S-exp every call, and there could be many calls). Perhaps there is a way to store the
current state of evaluation (and what needs to be evaluated next) in some kind of object
so it can be easily accessed, but right now it's just an idea.


