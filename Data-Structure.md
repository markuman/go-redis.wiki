In this page I try to explain the principles of the datastructure which is created in `redis` by `go-redis`.


# Strings

Strings can be easily stored and read with `SET` and `GET`.

    >> r.set('string', 'hello_github')

    ans =

    OK
    ...
    127.0.0.1:6379> get string
    "hello_github"

When your string includes whitespaces, the string will be serialized this way

    if (exist('OCTAVE_VERSION', 'builtin') == 5)
      % OCTAVE
      value = sprintf('%d,',uint8(value));
    else
      % MATLAB
      value = sprintf('%d,', unicode2native(char(uint8(value))));
    end

In general, you shouldn't care about it

    >> r.set('string', 'hello github');
    >> r.get('string');

    hello github

This is how it looks like in redis. The string is converted comma separated into uint8 bytes.

    127.0.0.1:6379> get string
    "104,101,108,108,111,32,103,105,116,104,117,98,"

Furthermore, those whitespace strings are marked with a second `SET`.

    127.0.0.1:6379> get string.serialstring
    "1"

This is the indicator for converting the comma separated uint8 byte serialization back into a human readable string.  
The back-converting is vectorized too.

    if (exist('OCTAVE_VERSION', 'builtin') == 5)
      % OCTAVE
      ret = char(sscanf(ret, '%d,')');
    else
      % MATLAB
      ret = native2unicode(sscanf(ret, '%d,')');
    end
    

# Arrays

When you're using `array2redis`, two lists using `RPUSH` will be created.  


The first list will be `keyname.values`.  
The values are stored _(like in the nature of GNU Octave and Matlab)_ in one column. It's simple [Column Major Order](https://en.wikipedia.org/wiki/Row-major_order). 

The second list is `keyname.dimension`.  
This is where the information of `size(array)` is stored. _(column major order too)_.

At least, `keyname` is the group of `keyname.values` and `keyname.dimension` using `SADD`.
