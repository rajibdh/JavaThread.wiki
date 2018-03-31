Welcome to the JavaThread wiki!

# Synchronized Keyword:
Every Object in Java has an intrinsic lock, it can also be called as mutext. If you call an Synchronized method of an object, you have the acquire intrinsic lock before you can call it. However, only one thread can acquire intrinsic lock at a time. For example, if thread1 has the intrinsic lock and thread2 wants to acquire it, then it has to wait until thread1 release its intrinsic lock.
