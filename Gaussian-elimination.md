### load script permanent into redis

currently we've to do this step by hand ... no automagic by go-redis yet.

    ✔ ~/git/go-redis/mex [master|✚ 1…8] 
    21:23 $ redis-cli SCRIPT LOAD "$(cat gaussian.lua)"
    "15d33d14f48708a38a828adbfb1f464798ad8e59"

### general workflow on GNU Octave/Matlab

To solve A*x = b, let's create A and b.

    >> r = redis; % initialize
    >> a = rand(10,10); % create a 10x10 random matrix
    >> b = (1:10)'; % create b
    >> r.array2redis(a); % save a in redis
    >> r.array2redis(b); % save b in redis

### calculate gaussian elimination 

... the calculation is made by lua inside of redis.

    >> tic, x = r.gaussian('a','b'); toc  
    Elapsed time is 0.019226 seconds.  


### compare the result

Result calculated by GNU Octave/Matlab

    >> a\b

    ans =

        2.9227
       11.7630
      -20.2694
       16.8191
        3.1782
        2.1669
        7.7981
       -5.2681
      -19.7751
       22.5863

Result calculated by Lua in Redis

    >> x

    x =

        2.9230
       11.7568
      -20.2734
       16.8185
        3.1813
        2.1696
        7.7941
       -5.2625
      -19.7732
       22.5893

Well, besides some rounding problems ... it looks fine.

### why?

Ever run out of memory in GNU Octave or Matlab? Well, 
- simple pump your huge matrices into a redis cluster (_never tried a redis cluster. any support/donations?_)
- pray for fast bandwidth
- worry about visualization or varification methodes of those data
- ... this is just a poc :)

