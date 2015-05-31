Because a Sprockell runs entirely in software, it is easy to set breakpoints and even debug it interactively. The main README of [martijnbastiaan/sprockell](https://github.com/martijnbastiaan/sprockell) suggests simulating the sprockells using `run` (defined in System.hs). This function, however, doesn't produce any output unless your Sprockell is manually set to use the `Put` instruction. Not very helpful! Luckily, `runDebug` also exists which also takes a function of type `SystemState -> IO ()`. This function is called on every cycle (which are synchronised across all running Sprockells). 

A very simple debugging function might look like:

```haskell
debug :: SystemState -> IO ()
debug _ = do 
    putStr "Hello world!\n"
    return ()
```

For a program with consisting of two instructions this would print "Hello world" twice. You could make it a bit more interactive by making it block until the user presses a key:

```haskell
debug :: SystemState -> IO ()
debug _ = do 
    putStr "Hello world!\n"
    getChar
    return ()
```

Obviously, you might do something useful with the user input (like pressing `m` for showing shared memory). You may also add specific breakpoints by adding a pattern match:

```haskell
debug :: SystemState -> IO ()
debug (_, _, _, ShMem (_, (5:xs), _)) = do
    putStr "First shared memaddr equals 5."
    getChar
    return ()
debug _ = return ()
```