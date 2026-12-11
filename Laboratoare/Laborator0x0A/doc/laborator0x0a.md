# Laborator 0x0A

## problema1

```erlang
% ~p este placeholder pentru sirul de format 
% ~n este pentru newline (\n)

% calculam suma elementelor pare dintr-o lista 

% functiile anonime au sintaxa fun(<arg>) -> ... end.

sum_even([]) -> 0 ; 
sum_even([H | T]) -> 
    if H rem 2 =:= 0 -> 
        H + sum_even(T) ;
    true -> 
        sum_even(T)
    end. 

fibo(X) when X < 1 -> 0 ; 
fibo(X) when X =:= 1 -> 1 ;
fibo(X) -> fibo(X - 1) + fibo(X - 2).

% pentru a lansa un thread, avem functia spawn 
% spawn(fun () -> ... end).

helloFromThread() -> 
    io:format("Hello from thread id ~p~n", [self()]),
    receive
        { hello, Id } -> io:format("Received hello from ~p~n", [Id]), helloFromThread() ; 
        _ -> io:format("unknown command~n"), helloFromThread() 
    end. 


main(_) -> 
    io:format("Hello, World! ~p~nList: ~p~n", [2, [1,2,3]]),
    io:format("sum_even(~p) = ~p~n", [[1,2,3,4,5], sum_even([1,2,3,4,5])]),
    io:format("fibo(~p) = ~p~n", [6, fibo(6)]),
    People = [{andrei, male, 45}, {ana, female, 57}, {amy, female, 12}, {peter, male, 62}, {john, male, 55}],
    io:format("~p~n", [People]),
    MalesOver50 = lists:filter(fun({_, Gender, Age}) -> Gender == male andalso Age >= 50 end, People),
    io:format("Filtered list: ~p~n", [MalesOver50]),
    Pid = spawn(fun () -> helloFromThread () end),
    Pid ! { hello, self() }, 
    Pid ! exit, 
    timer:sleep(500).
```