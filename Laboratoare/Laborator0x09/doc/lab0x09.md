# Laborator 0x09

## Descriere

Continuam cu concurenta in Haskell:
- comunicare asincrona cu `MVar` (`async` / `await`)
- problema filosofilor rezolvata cu STM (`TVar`, `retry`)
- problema lui Santa Claus cu STM (`retry`, `orElse`)

## pb1.hs: Comunicare asincrona cu MVar

Comunicare asincrona prin `MVar`:
- se creeaza un thread pentru fiecare actiune
- apoi se asteapta rezultatul actiunii respective

`async` lanseaza actiunea intr-un thread nou cu `forkIO` si pune rezultatul intr-un `MVar` gol.
`await` citeste rezultatul cu `readMVar`, care este blocant pana cand `MVar`-ul se umple.

```haskell
import Control.Concurrent 
 
{-
    Comunicare asincrona - MVar 
    se creeaza un thread pentru fiecare actiune 
    si apoi se asteapta rezultatul actiunii respective 
-}
 
data Async a = Async (MVar a)
 
async :: IO a -> IO (Async a)
async action = do 
    var <- newEmptyMVar 
    forkIO $ do 
        r <- action 
        putMVar var r 
    return $ Async var 
 
await :: Async a -> IO a 
await (Async var) = readMVar var 
 
fibo :: Int -> Int 
fibo 0 = 1 
fibo 1 = 1 
fibo n = fibo (n - 1) + fibo (n - 2)
 
main = do
    a1 <- async $ return (fibo 35) 
    a2 <- async $ return (fibo 36) 
    r1 <- await a1 
    r2 <- await a2 
 
    putStrLn $ "Hello from main!"
 
    print (r1, r2) 
    print (r1 + r2)
```

## pb2.hs: Problema filosofilor cu STM

Fiecare filosof executa la infinit urmatorul ciclu:
- asteapta sa manance
- ia furculita stanga
- ia furculita dreapta
- mananca
- elibereaza furculita stanga
- elibereaza furculita dreapta
- mediteaza

Probleme:
- **excludere mutuala:** doi filosofi diferiti nu pot folosi aceeasi furculita simultan
- **coada circulara:** filosofii se asteapta unul pe altul

**Deadlock:** fiecare filosof are o furculita si asteapta ca ceilalti vecini sa elibereze o alta furculita

**Starvation:** un filosof nu mananca niciodata

Solutie:
- daca luarea / eliberarea furculitelor sunt operatii atomice, atunci se elimina deadlock-ul
- daca actiunea de a manca are durata finita, atunci eliminam si starvation-ul

O furculita este un `TVar Bool` (`True` daca furculita este libera).
`takeFork` face `retry` cat timp furculita e ocupata.
`takeFork` este atomica (`STM ()`), dar noi rulam concurent in `IO ()`, asa ca folosim `atomically :: STM () -> IO ()`.
Luarea ambelor furculite se face in acelasi bloc `atomically`, deci un filosof ia ori ambele furculite, ori niciuna.

```haskell
import Control.Concurrent 
import Control.Concurrent.STM 
import Control.Monad 
 
{-
    Problema filosofilor 
 
    Fiecare filosof executa la infinit urmatorul ciclu:
    - asteapta sa manance 
    - ia furculita stanga 
    - ia furculita dreapta 
    - mananca 
    - elibereaza furculita stanga 
    - elibereaza furculita dreapta 
    - mediteaza 
 
    Probleme:
    - excludere mutuala: doi filosofi diferiti nu pot folosi 
                         aceeasi furculita simultan
    - coada circulara: filosofii se asteapta unul pe altul 
 
    Deadlock: fiecare filosof are o furculita si asteapta ca ceilalti vecini
              sa elibereze o alta furculita 
    Starvation: un filosof nu mananca niciodata 
 
    Solutie:
    - daca luarea / eliberarea furculitelor sunt operatii atomice, 
        atunci se elimina deadlock-ul 
    - daca actiunea de a manca are durata finita, atunci eliminam
        si starvation-ul
-}
 
type Fork = TVar Bool -- True daca furculita este libera 
type Name = String -- pentru numele filosofilor 
 
takeprint :: MVar String -> IO ()
takeprint stdo = do 
    msg <- takeMVar stdo 
    putStrLn msg 
 
-- implementam takeFork si releaseFork 
 
takeFork :: Fork -> STM ()
takeFork fork = do 
    b <- readTVar fork 
    if b then writeTVar fork False else retry  
 
releaseFork :: Fork -> STM ()
releaseFork fork = writeTVar fork True 
 
-- takeFork este atomica (STM())
-- noi rulam concurent in IO ()
-- atomically :: STM () -> IO ()
 
runPhilosopher :: MVar String -> (Name, (Fork, Fork)) -> IO ()
runPhilosopher stdo (name, (left, right)) = forever $ do 
    putMVar stdo $ name ++ " e flamand"
    atomically $ do 
        takeFork left 
        takeFork right 
    putMVar stdo $ name ++ " a luat cele doua furculite si acum poate manca" 
    threadDelay 2000000
    putMVar stdo $ name ++ " a terminat de mancat si acum mediteaza"
    atomically $ do 
        releaseFork left 
        releaseFork right 
    threadDelay 2000000 
 
philosophers :: [Name]
philosophers = ["Descartes", "Kant", "Nietzsche", "Marcus Aurelius", "Aristotel"]
 
 
main = do 
    stdo <- newEmptyMVar
 
    forks <- atomically $ do 
        localForks <- mapM (const $ newTVar True) [1..length philosophers]
        return localForks 
 
    let forkPairs = zip forks ((tail forks) ++ [head forks])
    
    let philsophersWithForks = zip philosophers forkPairs 
 
    mapM_ (forkIO . runPhilosopher stdo) philsophersWithForks
 
    forkIO $ forever $ takeprint stdo 
 
    -- return ()
 
    --getLine 
```

## pb3.hs: Problema lui Santa Claus cu STM

Avem un program cu:
- 10 thread-uri elf;
- 9 thread-uri ren;
- un thread Santa.

Elfii si renii formeaza grupuri de o anumita capacitate.
Dupa ce s-a realizat o grupare, ea este preluata de Santa:
- renii au prioritate fata de elfi
- Santa trebuie sa fie liber pentru a prelua o grupare noua

Dupa ce se formeaza un grup, el intra la Santa, desfasoara o anumita actiune si apoi pleaca.
Santa trebuie sa lase un grup nou numai dupa ce grupul anterior a plecat.
Toate thread-urile ruleaza la infinit.

### Ciclul de viata pentru elf/ren

- incearca sa intre intr-un grup;
- dupa ce grupul s-a format, el incearca sa intre la Santa;
- executa o actiune la Santa;
- pleaca de la Santa.

### Portile

Dupa ce grupul se formeaza, primeste doua "porti":
- una de intrare
- una de iesire

Fiecare membru al grupului intra prin poarta de intrare si apoi iese prin cea de iesire.
Portile sunt operate si ele de catre Santa.

- `Gate` = numarul maxim de chei + un `TVar Int` cu numarul de chei disponibile
- `passGate` — un membru ia o cheie; face `retry` cat timp nu mai sunt chei
- `operateGate` — Santa da cheile (seteaza `n`), apoi asteapta pana cand toate cheile au fost luate
- `Group` = capacitatea grupului + un `TVar (Int, Gate, Gate)` cu numarul de locuri libere ramase si cele doua porti
- `joinGroup` — un elf/ren ocupa un loc in grup si primeste portile; face `retry` daca grupul e plin
- `awaitGroup` — Santa asteapta pana cand grupul e complet, apoi il reseteaza cu porti noi
- `orElse` — Santa incearca intai grupul de reni, iar daca acesta face `retry`, incearca grupul de elfi (asa obtinem prioritatea renilor)

```haskell
import Control.Concurrent 
import Control.Concurrent.STM
import Control.Monad 
{-
Avem un program cu 
- 10 thread-uri elf;
- 9 thread-uri ren;
- un thread Santa.
 
Elfii si renii formeaza grupuri de o anumita capacitate 
Dupa ce s-a realizat o grupare, ea este preluata de Santa 
    - renii au prioritate fata de elfi 
    - Santa trebuie sa fie liber pentru a prelua o grupare noua 
 
dupa ce se formeaza un grup, el intra la Santa, 
desfasoara o anumita actiune
si apoi pleaca 
 
Santa trebuie sa lase un grup nou numai dupa ce grupul anterior 
a plecat 
 
toate thread-urile ruleaza la infinit 
-}
 
{-
Ciclul de viata pentru elf/ren 
 
- incearca sa intre intr-un grup;
- dupa ce grupul s-a format, el incearca sa intre la Santa;
- executa o actiune la Santa;
- pleaca de la Santa.
-}
 
{-
    dupa ce grupul se formeaza, primeste doua "porti"
    - una de intrare 
    - una de iesire 
    fiecare membru al grupului intra prin poarta de intrare 
    si apoi iese prin cea de iesire 
 
    portile sunt operate si ele de catre Santa 
-}
 
delay :: IO () 
delay = threadDelay 2000000
 
writeStdOut stdw str = do 
    takeMVar stdw 
    putStrLn str 
    putMVar stdw () 
 
                   -- nr maxim de chei 
data Gate = MkGate Int (TVar Int)
                        -- nr de chei disponibile 
 
newGate :: Int -> STM Gate 
newGate n = do 
    tv <- newTVar 0 
    return $ MkGate n tv 
 
passGate :: Gate -> IO () 
passGate (MkGate n tv) = atomically $ do 
    n_left <- readTVar tv -- citim numarul de chei ramase 
    if n_left == 0 
        then 
            retry 
        else 
            writeTVar tv (n_left - 1)
 
-- cheile sunt date de Santa 
operateGate :: Gate -> IO () 
operateGate (MkGate n tv) = do 
    atomically $ writeTVar tv n 
    atomically $ do 
        n_left <- readTVar tv 
        if n_left > 0 
            then 
                retry 
            else 
                return () 
                    
                     -- capacitatea unui grup
data Group = MkGroup Int (TVar (Int, Gate, Gate))
                                -- nr de locuri libere ramase 
 
newGroup :: Int -> IO Group 
newGroup n = atomically $ do 
    -- vom crea si cele doua porti pentru grup 
    -- fiecare poarta cu un numar maxim de n chei 
    g1 <- newGate n 
    g2 <- newGate n 
    tv <- newTVar (n, g1, g2)
    return (MkGroup n tv)
 
joinGroup :: Group -> IO (Gate, Gate)
joinGroup (MkGroup n tv) = atomically $ do 
    (n_left, g1, g2) <- readTVar tv 
    if n_left == 0 
        then 
            retry 
        else do 
            writeTVar tv (n_left - 1, g1, g2)
            return (g1, g2)
 
-- Santa controleaza acum formarea grupurilor si accesul la porti 
 
awaitGroup :: Group -> STM (Gate, Gate)
awaitGroup (MkGroup n tv) = do 
    (n_left, g1, g2) <- readTVar tv 
    if n_left > 0 
        then 
            retry 
        else do 
            new_g1 <- newGate n 
            new_g2 <- newGate n 
            writeTVar tv (n, new_g1, new_g2)
            return (g1, g2) 
 
helper :: Group -> IO () -> IO ()
helper group do_task = do 
    (in_gate, out_gate) <- joinGroup group 
    passGate in_gate 
    do_task 
    passGate out_gate 
 
meetInStudy :: Int -> MVar () -> IO () 
meetInStudy id stdw = writeStdOut stdw ("Elf " ++ show id ++ " meetig in the study")
 
deliverToys :: Int -> MVar () -> IO ()
deliverToys id stdw = writeStdOut stdw ("Reindeer " ++ show id ++ " delivering toys")
 
elfHelper :: Group -> Int -> MVar () -> IO ()
elfHelper group id stdw = helper group (meetInStudy id stdw)
 
reindeerHelper :: Group -> Int -> MVar () -> IO ()
reindeerHelper group id stdw = helper group (deliverToys id stdw)
 
elf :: Group -> Int -> MVar () -> IO ThreadId 
elf group id stdw = (forkIO . forever) $ do 
    elfHelper group id stdw 
    delay 
 
reindeer :: Group -> Int -> MVar () -> IO ThreadId 
reindeer group id stdw = (forkIO . forever) $ do 
    reindeerHelper group id stdw 
    delay 
 
chooseGroup :: Group -> String -> STM (String, (Gate, Gate))
chooseGroup group task = do 
    gates <- awaitGroup group 
    return (task, gates)
 
santa :: Group -> Group -> IO () 
santa elf_group rein_group = do 
    (task, (in_gate, out_gate)) <- atomically $ orElse 
        (chooseGroup rein_group "deliver toys")
        (chooseGroup elf_group "meet in my study") 
    putStrLn $ "Let's " ++ task
    operateGate in_gate 
    operateGate out_gate 
 
main = do 
    stdw <- newMVar () 
    elf_group <- newGroup 3 
    sequence_ [elf elf_group n stdw | n <- [1..10]]
 
    rein_group <- newGroup 9 
    sequence_ [reindeer rein_group n stdw | n <- [1..9]]
 
    forever (santa elf_group rein_group)
```
