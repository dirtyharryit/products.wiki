# The idea

The whole [Abductor](Abductor) solution is built around the idea, that:
- some data on each computer **can be more precious/valuable than others** - both for their owner, and for attacker/agent (eg. a private diary with many interesting details is usually more valuable than random invoices, which in turn are more valuable than browser history, which in turn is more valuable than some system files)
- it is possible to implement a mechanism, that will roughly estimate the value of given file or directory (of course with some level of uncertainty) and will arrange the proper order of copying such files/directories to external drive


# Solution

Classifier uses a set of rules, that implement this idea, to identify the most valuable data on the computer, and copy them to your drive in the best possible order: descending the value. It guarantees, that if you need to break the process after eg. 30 seconds, 4 minutes, 1 hour etc., you will still have the most valuable data, that were possible to copy in that time and conditions.