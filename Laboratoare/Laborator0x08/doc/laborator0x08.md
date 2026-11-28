# Laborator 0x08 
|TVar | MVar|
|-|----|
|comportament atomic| -|
| nu este niciodata vid| - | 

## Problema 1:

```haskell
import Control.Concurrent 
import Control.Concurrent.STM 
 
type AccountSTM = TVar Int 
 
depositSTM :: AccountSTM -> Int -> STM ()
depositSTM acc amount = do 
    currentAmount <- readTVar acc 
    writeTVar acc (currentAmount + amount)
 
withdrawSTM :: AccountSTM -> Int -> STM ()
withdrawSTM acc amount = do 
    currentAmount <- readTVar acc 
    writeTVar acc (currentAmount - amount)
 
showBalance :: AccountSTM -> String -> IO ()
showBalance acc accName = do 
    currentAmount <- atomically $ readTVar acc 
    putStrLn $ "In contul " ++ accName ++ " avem: " ++ (show currentAmount)
 
transfer :: AccountSTM -> AccountSTM -> Int -> IO ()
transfer from to amount = atomically $ do 
    {-withdraw from amount 
    -- avem o inconsistenta 
    -- apare un data race 
    -- exista sau momente de duplicare 
    -- sau momente cand banii nu exista in niciunul dintre 
    -- cele doua conturi 
    -- obs: compozitia a doua operatii thread-safe atomice
    -- nu este necesar atomica
    deposit to amount
    -}
    withdrawSTM from amount 
    depositSTM to amount 
    {-
        acum avem garantia ca putem compune functii atomice 
        incat rezultatul sa fie atomic 
    -}
 
main :: IO ()
main = do 
    (a, b) <- atomically $ do 
        a <- newTVar 1000
        b <- newTVar 1000 
        return (a, b)
    forkIO $ transfer a b 300 
    threadDelay 5000000
    showBalance a "a"
    showBalance b "b"
 
{-
    tranzactie - secventa de operatii care sunt executate ca un
                 tot unitar 
        A - atomicitate
        C - consistenta 
        I - izolare - op. dintr-o tranzactie sunt indep. de alte
                      tranzactii care se desfasoara simultan
        D - durabilitate 
 
-}
 
{-
    implementare atomicitatii in Haskell 
    - MutVar# pragma-types - varianta low-level 
      casMutVar ... (cas = compare-and-swap)
      secventa de cod care se apropie de implementarea hardware
    - prin variabile atomice (IORef a)
      o varianta construita tot peste cas (compare-and-swap)
    - prin monada STM (Software Transactional Memory)
      sincronizare implicita (fara lock-uri)
      blocuri de cod executate atomic 
 
 
-}
 
{-
    Monada STM - asemanatoare monadei IO 
    nu mai avem MVar, avem TVar (variabile tranzactionale)
    in loc de takeMVar avem readTVar 
    in loc de putMVar avem writeTVar 
    avem functia 
        atomically :: STM a -> IO a 
    care ne permite executarea atomica pe un thread 
    retry :: STM a 
        daca apelam retry, tranzactia curenta este 
        abandonata si va fi reincercata la un moment 
        de timp ulterior 
 
-}

```