# Introduction
Hello! Coolua (Cool Object-Oriented Lua) is a Java-like take on object-oriented solutions in the Lua 5.1 programming language. Java's language provides a comprehensive set of object-oriented features and offers a wide variety of tools and features to make developing software easier. Lua is a scripting language that is built to be light-weight and fast, however it doesn't have a full-blown class-system like Java.

Thanks to meta-tables, meta-methods and functables in Lua, the following is possible:
- Table read/write access is manageable.
- Tables can be made read-only.
- Functions can mediate and call other tables while storing information about calls.

What does this mean? One can implement a strict environment where all values accessed, assigned, and all functions called can be checked and managed by custom code. **This is everything needed to formulate a Java-like class framework.**

# The Why
As powerful as Lua scripting is in many environments for projects, the ability to manage growing codebases becomes cumbersome without manually adding checks to code. This can make Lua's code illegible in some cases, depending on what is checked. Having a framework can aid in ensuring fields are properly defined and parameters are valid for a function-call. With a framework that handles these tasks, developers can spend more time focusing on their software and less managing and mitigating potentially deep and time-consuming debugging sessions for non-checked components in their codebase.

# The Who
Anyone. If one wants a framework to use for writing their projects (big or small), then Coolua is there to help.

# The How
It's simple: Copy the Coolua code and follow the guides for writing classes and interfaces. You can then call the code as normal Lua and the objects will act like Java class instances.

# Notes
It's not Java. All API that Java provides isn't available in Coolua. Coolua provides a framework that emulates the class-object framework, not implementing the full JDK library.