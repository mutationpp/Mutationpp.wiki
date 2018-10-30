    Archive: communication (email)
    From: JB Scoggins
    To: J Lachaud, V Leroy
    Date: 2017/09/11

Hi Vincent and Jean,

The new database format actually allows the user to control the default behavior of each collision integral type in the <defaults> node of the database (located in `data/transport/collisions.xml`).  For example, the default behavior for neutral-neutral collisions is currently setup as follows:

```xml
<neutral-neutral>
    <!-- Warn user if missing Q11 or Q22 -->
    <Q11 type="warning" value="1.0e-20"/>
    <Q22 type="warning" value="1.0e-20"/>
          
    <Ast type="from A*"/>
    <Bst type="constant" value="1.15" ref="Wright2005"/>
    <Cst type="constant" value="0.92" ref="Wright2005”/>
</neutral-neutral>
```

This basically tells M++ that, for example, in the event that it doesn’t find the Q11 integral for a particular neutral-neutral collision pair explicitly in the database, it should throw a warning and use a constant value of 1.0e-20 when evaluating this integral.  The same is setup for Q22.  However, the defaults for the ratios A*, B*, and C* are different.  Namely, the ratio A* will be computed from the equation for A* where A* = Q22/Q11, given Q22 and Q11 (you could also have specified Q22 from Q11 and A* or Q11 from Q22 and A* in the same way).  B* and C* are taken as constant values by default, 1.15 and 0.92, respectively.  The nice thing about this approach is that anything can be put for the default.  If you want, you could default to some explicitly defined collision integral by simply copy and pasting its definition from somewhere in the database.  For example, let’s say that for whatever reason, if you don’t have data for some neutral-neutral pairs and you want to default to the value for the (C2,C2) Q11 and Q22 collision integrals.  In that case, you could just replace the Q11 and Q22 nodes above with

```xml
<Q11 type="exp-poly" units="Å-Å" ref="Bellemans">
    -4.942712e-03 1.183714e-01 -1.093423e+00 7.067818e+00 </Q11>
<Q22 type="exp-poly" units="Å-Å" ref="Bellemans">
    -5.214044e-03 1.228121e-01 -1.104063e+00 7.128907e+00 </Q22>
```

which I took from the (C2,C2) entry in the database.  If instead you want to print an error message and force M++ to exit when you are missing data, you can use

```xml
<Q11 type=“error” />
<Q22 type=“error" />
```

In the case of ion-neutral interactions, we try something a bit smarter which is to use a Langevin potential for the collision integrals, which only requires knowing the dipole polarizability of the neutral species.  Polarizabilities are included for several species below the defaults node.  The “Langevin” collision integral type will search for the neutral’s polarizability value, and if it finds it, then it will use the Langevin potential to generate the appropriate collision integral data.  If it doesn’t find it, then you get a missing collision integral error.  Finally, if you look at the database, you will also see that no charged collision integrals need to be specified because all charged collisions can be accurately evaluated using the Debye-Hückel potential and thus this is setup as the default for charged interactions.

I think this approach is much better than the one before for several reasons.  1) You can know what the default behavior is by looking directly at the database without needing to sift through a bunch of code and 2) the default behavior can be easily customized to the user’s preferences/needs.  As shipped, the defaults are what we consider to be “best practices”.  In the future, I would like to add the ability to use mixing rules and Lennard-Jones parameters to provide a better alternative to the constant value and warning currently in place for neutral-neutral collisions, similar to how the Langevin potential is used for ion-neutral interactions.  But for now, this is not in place.

That was probably a much longer reply than you wanted, but I hope it is a bit clearer what is going on.  If you simply want to turn the warning off and use a constant value, you can do this using

```xml
<Q11 type=“constant” value=“1.0e-20" />
<Q22 type=“constant” value=“1.0e-20” />
```

in place of the “warning” collision integrals in the defaults.  But just know that this is not a very good way of doing it in my opinion because you should really be aware that you are missing data which may adversely affect your results.  

Best,

JB
