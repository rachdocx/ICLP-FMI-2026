# Laborator 0x0B

## exemple probleme

1. comunicare client server
2. automate finite: problema cu o parcare

## Thread-uri:
- lansare proces:

```erlang
pid = spawn(fun(args) -> body end)
```

- comunicare: prin operatorul !

```erlang
Pid ! msg 
```

Daca vrem sa transmitem f(x1, x2, ..., xn), folosim tupluri

```erlang
Pid ! {f, x1, x2, ..., xn}
```
## 1. Double number

```erlang
helloFromThread() -> 
    io:format("Thread id: ~p~n", [self()]),
    receive
        { hello, SenderId } -> 
            io:format("Received hello from ~p!~n", [SenderId]),
            helloFromThread();
        { doubleNumber, N, SenderId } -> 
            io:format("Double of ~p is ~p~n", [N, 2 * N]),
            SenderId ! {doubleNumberResult, 2 * N, self()},
            helloFromThread();
        _ -> 
            io:format("Unknown command~n"),
            helloFromThread()
    end.

main(_) -> 
    io:format("Lab 2 Erlang~n"),
    io:format("Main Thread Id: ~p~n", [self()]),
    Pid = spawn(fun() -> helloFromThread() end),
    Pid ! { hello, self() },
    Pid ! { doubleNumber, 2, self() },
    Pid ! unknown,
    receive 
        {doubleNumberResult, Res, _SenderId} -> 
            io:format("Result is ~p~n", [Res])
    end,
    timer:sleep(1000).
```
## 2. Client - Server

```erlang
% scriem un program client-server 
% cu scopul de a face o actiune pe o lista de intregi (pe fiecare element al listei)

server_loop() ->
    receive 
        {From, {double, Number}} ->
            From ! {self(), Number * 2},
            server_loop();
        {From, _} ->
            From ! {self(), error},
            server_loop()
    end. 

client(Pid, Parent, Request) ->
    R = begin 
        Pid ! {self(), Request}, 
        receive 
            {Pid, Response} -> Response
        end 
    end,
    Parent ! {self(), Request, R}.


gather_results(0, Acc) -> lists:reverse(Acc);
gather_results(N, Acc) -> 
    receive 
        {_Pid, X, R} -> gather_results(N - 1, [{X, R} | Acc])
    end. 

client_loop(Pid, Length) -> 
    Parent = self(),
    Pids = [spawn(fun () -> client(Pid, Parent, {double, X}) end) || X <- lists:seq(Length, 1, -1)],
    gather_results(length(Pids), []).

main(_) ->
    Server = spawn(fun() -> server_loop() end),
    Results = client_loop(Server, 5),
    io:format("Result: ~p~n", [Results]).
```

## 3. Automat Finit: Parcare
 if else in erlang:
```erlang
if cond -> trueCond;
true -> elseCond

adica else trebuie sa fie true si facut explicit
```

```erlang
% simulam o parcare 
% avem trei thread-uri: parking, gate, car 
% implementam parcarea printr-un automat finit 

% pentru fiecare rol (thread) in parte vom avea 
% - o stare initiala 
% - loop-ul 

start_parking(TotalSpaces) -> 
    spawn(fun () -> parking_loop(open, TotalSpaces, []) end).

parking_loop(State, SpacesLeft, Cars) ->
    io:format("Parcare: Stare: ~p, Locuri libere: ~p, Masini parcate: ~p~n", [State, SpacesLeft, Cars]),
    receive
        {request_entry, CarPid} when State =:= open, SpacesLeft > 0 -> 
            io:format("Primim accesul masinii ~p~n", [CarPid]),
            CarPid ! {entry_granted, self()},
            parking_loop(State, SpacesLeft - 1, [CarPid | Cars]);

        {request_entry, CarPid} when State =:= open, SpacesLeft =:= 0 ->
            io:format("Parcarea este plina, se refuza accesul masinii ~p~n", [CarPid]),
            parking_loop(full, SpacesLeft, Cars);

        {request_entry, CarPid} when State =:= full -> 
            io:format("Parcarea este plina, se refuza accesul masinii ~p~n", [CarPid]),
            parking_loop(full, SpacesLeft, Cars);

        {car_exit, CarPid} -> 
            io:format("Masina ~p iese din parcare~n", [CarPid]),
            NewCars = lists:delete(CarPid, Cars),
            NewSpaces = SpacesLeft + 1,
            NewState = if NewSpaces > 0 -> open; true -> full end, 
            parking_loop(NewState, NewSpaces, NewCars);

        _ -> 
            io:format("Comanda necunoscuta~n"),
            parking_loop(State, SpacesLeft, Cars)
    end.


start_gate() -> spawn(fun() -> gate_loop(closed) end).

gate_loop(State) -> 
    io:format("Poarta: Stare: ~p~n", [State]),
    receive 
        open_gate when State =:= closed -> 
            io:format("Deschidem poarta~n"),
            gate_loop(open);
        close_gate when State =:= open -> 
            io:format("Inchidem poarta~n"),
            gate_loop(closed);
        open_gate when State =:= open -> 
            io:format("Poarta este deja deschisa~n"),
            gate_loop(State);
        close_gate when State =:= closed -> 
            io:format("Poarta este deja inchisa~n"),
            gate_loop(State);
        _ -> 
            io:format("Comanda necunoscuta la poarta~n"),
            gate_loop(State)
    end. 

start_car(ParkingPid, GatePid) -> spawn(fun() -> car_loop(waiting, ParkingPid, GatePid) end).

car_loop(State, ParkingPid, GatePid) -> 
    io:format("Masina: Stare: ~p~n", [State]),
    case State of 
        waiting -> 
            ParkingPid ! { request_entry, self() }, 
            receive 
                {entry_granted, _Parking} -> 
                    io:format("Acces permis. Cerem deschiderea portii~n"),
                    GatePid ! open_gate, 
                    io:format("Intram in parcare~n"),
                    GatePid ! close_gate, 
                    car_loop(parking, ParkingPid, GatePid);
                _ -> 
                    io:format("Acces refuzat. Asteptam...~n"),
                    timer:sleep(1000),
                    car_loop(waiting, ParkingPid, GatePid)
            end;

        parking -> 
            timer:sleep(3000),
            io:format("Iesim din parcare~n"),
            ParkingPid ! {car_exit, self()}, 
            GatePid ! open_gate,
            io:format("Iesire propriu-zisa din parcare~n"),
            GatePid ! close_gate, 
            car_loop(waiting, ParkingPid, GatePid)
    end.

main(_) -> 
    ParkingPid = start_parking(2),
    GatePid = start_gate(),
    Car1 = start_car(ParkingPid, GatePid),
    Car2 = start_car(ParkingPid, GatePid),
    Car3 = start_car(ParkingPid, GatePid),
    Car1 ! {request_entry, ParkingPid},
    timer:sleep(500),
    Car2 ! {request_entry, ParkingPid},
    timer:sleep(500),
    Car3 ! {request_entry, ParkingPid},
    timer:sleep(500),
    Car1 ! {exit_parking, ParkingPid},
    timer:sleep(500),
    Car3 ! {exit_parking, ParkingPid},
    timer:sleep(500),
    Car1 ! {exit_parking, ParkingPid}, 
    timer:sleep(500),
    Car2 ! {request_entry, ParkingPid},
    timer:sleep(500),
    Car1 ! {unknown, ParkingPid},
    timer:sleep(500).
```

tema(cred):

Intr-o casa exista mai multe pisici care sunt hranite prin intermediul unui \textit{feeder}. Stim ca o pisica poate sau sa astepte sa primeasca de mancare (\textit{waiting}), sau sa manance (\textit{eating}), iar \textit{feeder}-ul poate fi ori intr-o stare de asteptare, \textit{idle}, in care primeste cererile din partea proceselor pisica, ori intr-o stare activa, \textit{feeding}, in care hraneste o singura pisica. \textit{Feeder}-ul trebuie sa distribuie mancare pe rand, in ordinea cererilor, iar o pisica poate sa manance doar un interval de 3 secunde. Implementati acest scenariu, utilizand modelul actorilor, si considerati o simulare cu 5 pisici care trebuie hranite.
