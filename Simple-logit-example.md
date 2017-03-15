Simple example:
```
arma::mat U(2,3);
U  << 1.6 << 3.2 << 1.1 << arma::endr
   << 2.9 << 1.0 << 3.1 << arma::endr;
    
arma::mat mu(2,3);
mu << 1.0 << 3.0 << 1.0 << arma::endr
   << 2.0 << 1.0 << 3.0 << arma::endr;
```