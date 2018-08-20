Welcome to the Python wiki
# when using modules
1. create modules in script
2. import modules_name

***

`import fibo as dd`

`dd.fib(500)`   > > 1 1 2 3 5 8 13 21 34 55 89 144 233 377

`dd.fib2(400)`  > > [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377]

[Python tutorials](https://docs.python.org/2.7/tutorial/modules.html)

`from fibo import fib as fibonacci`

`fibonacci(500)` > > 1 1 2 3 5 8 13 21 34 55 89 144 233 377

***
[__name__ == "__main__"](https://stackoverflow.com/questions/419163/what-does-if-name-main-do)

[Executing modules as scripts](https://docs.python.org/2.7/tutorial/modules.html)

***
[User-defined Exceptions](https://docs.python.org/2.7/tutorial/errors.html)>not understand yet

***
zip [ZIP use](https://stackoverflow.com/questions/15819980/calculate-mean-across-dimension-in-a-2d-array)

***
range()


    >>> a = ['Mary', 'had', 'a', 'little', 'lamb']
    >>> for i in range(len(a)):
    ...     print i, a[i]
    ...
    0 Mary
    1 had
    2 a
    3 little
    4 lamb

***
Keyword Arguments

    def cheeseshop(kind, *arguments, **keywords):
    print "-- Do you have any", kind, "?"
    print "-- I'm sorry, we're all out of", kind
    for arg in arguments:
        print arg
    print "-" * 40
    keys = sorted(keywords.keys())
    for kw in keys:
        print kw, ":", keywords[kw]

    cheeseshop("Limburger", "It's very runny, sir.",
           "It's really very, VERY runny, sir.",
           shopkeeper='Michael Palin',
           client="John Cleese",
           sketch="Cheese Shop Sketch")

    -- Do you have any Limburger ?
    -- I'm sorry, we're all out of Limburger
    It's very runny, sir.
    It's really very, VERY runny, sir.
    ----------------------------------------
    client : John Cleese
    shopkeeper : Michael Palin
    sketch : Cheese Shop Sketch

***
function enumerate()

    >>> for i, v in enumerate(['tic', 'tac', 'toe']):
    ...     print i, v
    ...
    0 tic
    1 tac
    2 toe

***
method iterates()

    >>> knights = {'gallahad': 'the pure', 'robin': 'the brave'}
    >>> for k, v in knights.iteritems():
    ...     print k, v
    ...
    gallahad the pure
    robin the brave

***
类的调用
    class a:
        def __init__(self):
            self.arr1 = "i am xiaobai"
 
        def print_out(self,x):
            print x
    class b:
        def main(self):
            mya = a() 
            mya.print_out(mya.arr1)
    bn = b() 
    bn.main()

***
[sort reverse](https://www.dr-chuck.com/csev-blog/2010/01/fun-python-syntax-operator-itemgetter-sorted-and-lambda-functions-oh-my/)

