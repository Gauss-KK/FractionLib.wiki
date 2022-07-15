Welcome to the **FractionLib** wiki!

I have developed [FractionLib.dll (a library for calculating fraction numbers)](https://github.com/Gauss-KK/FractionLib), which is a dll library working on .NET Framework 4.6 above.

**FractionLib** uses the BigInteger class of System.Numercics as its base integers for numerators and denominators.

Using **FractionLib.dll**, we can calculate fraction numbers like as:
```C#

    using System;
    using System.Numerics;
    using knumercs;

    // ......
    // ......

    MyFraction f3 = new MyFraction(0.3);
    MyFraction f2 = new MyFraction(0.2);
    MyFraction f1 = new MyFraction(0.1);
    MyFraction zero = new MyFraction(0, 1);
    Console.WriteLine("f3 - f2 - f1 = {0}    Is f3 - f2 - f1 a fraction zero ? {1}", f3 - f2 - f1, f3 - f2 - f1 == zero);
    Console.WriteLine("0.3 - 0.2 - 0.1 = {0}", 0.3 - 0.2 - 0.1);   // Output is-2.77555756156289E-17

```

 

