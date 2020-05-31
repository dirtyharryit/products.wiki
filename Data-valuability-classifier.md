# The idea

The whole [Abductor](Abductor) solution is built around the idea, that:
- some data on each computer **can be more precious/valuable than others** - both for their owner, and for attacker/agent
- it is possible to implement a mechanism, that will roughly estimate the value of given file or directory (of course with some level of uncertainty) and will arrange the proper order of copying such files/directories to external drive

For example:

- a private diary with many interesting personal details and confessions, plans etc., is usually more valuable than random PDF invoices
- these random PDF invoices are usually still more valuable than unfiltered browser history
- this browser history is usually more valuable than directory with application installers
- and these installers are more valuable than Windows system files

# Why don't just copy everything?

TL;DR because usually there is no time.

Imagine a jewelry store, for example like this one:
![Example jewelry store](https://i.pinimg.com/originals/98/98/1c/98981c527f88ff913c4e3f4ca447fc7e.jpg)

- there are many places with jewellery, of different types, quality and prices - literally **thousands** of cheap rings and necklaces
- there is no time to take them all, since after 30-90 seconds, the whole store will be surrounded by the police
- the key to successful robbery is to identify the most valuable items, grab only them, and flee until it's still possible

### Copying data from someone's computer resembles the same problem:

- attacker has a **very limited time**
- there can be consequences (eg. legal), if the owner finds out, that his/her computer is being copied
- even after the action is finished

So it is critical to perform the attack:
- in hidden or disguised form
- as fast as possible

# The solution

Data valuability classifier uses a set of rules, that implement this idea, to identify the most valuable data on the computer, and copy them to your drive in the best possible order: descending the value. It guarantees, that if you need to break the process after eg. 30 seconds, 4 minutes, 1 hour etc., you will still have the most valuable data, that were possible to copy in that time and conditions.

# What kinds of data are recognized?

Our standard version is tuned to recognize polish data and applications:
- various documents, photos and other unstructured user-generated data (as described above)
- legal - eg. notary/attorney data and access to central registries (by penetrating installed software, mainly Wolters Kluwer products)
- medical (by penetrating installed software: Kamsoft, DrEryk, Comarch)
- from ERP systems of various size (from small "Symfonia" systems up to Oracle deployments)
- source code (separating the actual code from artifacts and other unneeded stuff, eg. Android user projects from Android AVD images)

We can prepare rules specific for any other country. However, in some cases we may need customer's assistance in getting access to some specialized/restricted software.

# Licensing and legal info

[Abductor](Abductor) is a closed source software, available to buy only for police officers, special agents and corporate red teams. Its usage is always a subject to local legislation, and the user is solely responsible for all potential law infringements and/or misfeasances of duties.

Intention of this product, is not an incitement for a crime. Rather, Abductor is mainly intended to for use in countries (eg. China, Brazil etc.), where using such tools is legal, or at most, can be a subject to possible disciplinary (not legal) action between the end user and his/her employer.

More information is available after signing a Non-Disclosure Agreement.

# Pricing

[Abductor](Abductor) pricing starts with as low as $20.000 (excluding taxes), and always includes preparing a custom version for each client.
