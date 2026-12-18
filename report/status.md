FAILED

<pre>Checker class biz.lermitage.sub.service.checker.impl.InkscapeChecker failed, ignoring
java.lang.NullPointerException
	at biz.lermitage.sub.service.checker.impl.InkscapeChecker.check(InkscapeChecker.kt:26)
	at biz.lermitage.sub.Application.run(Application.kt:58)
	at org.springframework.boot.SpringApplication.lambda$callRunner$1(SpringApplication.java:782)
	at org.springframework.util.function.ThrowingConsumer$1.acceptWithException(ThrowingConsumer.java:71)
	at org.springframework.util.function.ThrowingConsumer.accept(ThrowingConsumer.java:49)
	at org.springframework.util.function.ThrowingConsumer$1.accept(ThrowingConsumer.java:75)
	at org.springframework.boot.SpringApplication.callRunner(SpringApplication.java:790)
	at org.springframework.boot.SpringApplication.callRunner(SpringApplication.java:781)
	at org.springframework.boot.SpringApplication.lambda$callRunners$0(SpringApplication.java:766)
	at java.base/java.util.stream.ForEachOps$ForEachOp$OfRef.accept(ForEachOps.java:186)
	at java.base/java.util.stream.SortedOps$SizedRefSortingSink.end(SortedOps.java:357)
	at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:571)
	at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:560)
	at java.base/java.util.stream.ForEachOps$ForEachOp.evaluateSequential(ForEachOps.java:153)
	at java.base/java.util.stream.ForEachOps$ForEachOp$OfRef.evaluateSequential(ForEachOps.java:176)
	at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:265)
	at java.base/java.util.stream.ReferencePipeline.forEach(ReferencePipeline.java:632)
	at org.springframework.boot.SpringApplication.callRunners(SpringApplication.java:766)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:317)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1355)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1344)
	at biz.lermitage.sub.ApplicationKt.main(Application.kt:143)
	at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)
	at java.base/java.lang.reflect.Method.invoke(Method.java:565)
	at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:95)
	at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:53)
	at org.springframework.boot.loader.launch.JarLauncher.main(JarLauncher.java:29)

</pre>