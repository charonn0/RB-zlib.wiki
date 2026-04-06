# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).Tune

## Method Signatures
```realbasic 
 Function Tune(GoodLength As Integer, MaxLazy As Integer, NiceLength As Integer, MaxChain As Integer) As Boolean
```

## Remarks
Fine tune deflate's internal compression parameters. This should only be used by someone who understands the algorithm used by zlib's deflate for searching for the best matching string, and even then only by the most fanatic optimizer trying to squeeze out the last compressed bit for their specific input data.