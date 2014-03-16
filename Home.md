{:toc}

[TOC]

@@TOC@@


Scala
=====

Collections
------------
* List
* Set
* Map
```scala
List(1,2,3).map(n => n * 2).sum
```

Macros
------
]:>


Typeclasses
-----------
* JsonConverter, JsonWriter, Expression, ExpressionEvaluator. http://www.youtube.com/watch?v=sVMES4RZF-8 (Marakana)
* SO: Benefits http://stackoverflow.com/questions/13963070/scala-typeclass-example-how-to-explain-the-benefits
* Neophyte's Guide http://danielwestheide.com/blog/2013/02/06/the-neophytes-guide-to-scala-part-12-type-classes.html
* Raster Image Processing http://www.youtube.com/watch?v=D3VBVGhZ1SE
  * stephenjudkins / pureimage https://github.com/stephenjudkins/pureimage
* Typeclass Pattern - An Alternative to Inheritance http://www.youtube.com/watch?v=yYo0gANYViE

Play framework
==============
TBD

JVM
====
* Garbage Collector
 * Everything I Ever Learned about JVM Performance Tuning @twitter http://www.infoq.com/presentations/JVM-Performance-Tuning-twitter
 * http://www.cubrid.org/blog/dev-platform/understanding-java-garbage-collection/
 * GC Tuning http://www.oracle.com/technetwork/java/javase/gc-tuning-6-140523.html
 * http://www.cubrid.org/blog/tags/Garbage%20Collection/
* ??
 * Choosing Executor Service http://blog.jessitron.com/2014/01/choosing-executorservice.html
* Enabling Java in Latency Sensitive Environments http://www.infoq.com/presentations/java-tuning-latency
 * Zing http://www.azulsystems.com/products/zing/whatisit
 * jHiccup https://github.com/giltene/jHiccup
 * TTSP - Time To Safe Point
 * Extreme outlier cost: Biased Locking, Counted loops optimization
 * Lock deflection, Weak references, Soft references, finalizers
 * THP - Transparent Huge Pages
 * Gil Tene @ InfoQ http://www.infoq.com/author/Gil-Tene
 * Choosing a Garbage Collector http://www.azulsystems.com/sites/default/files/images/Understanding_Java_Garbage_Collection_v3.pdf