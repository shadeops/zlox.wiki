# Intro
Welcome to my explorations into writing Lox interpreters from the wonderful [Crafting Interpreters Book](https://craftinginterpreters.com) in [Zig](https://ziglang.org/).

While there already a few different implementations for [Lox in Zig](https://github.com/munificent/craftinginterpreters/wiki/Lox-implementations#zig) my goal was to use this as an excuse to learn Zig and a bit about writing interpreters.

# Overall Goals
- Implement the Tree Walk Interpreter.
- Implement the Bytecode Interpreter.
- Avoid looking at the other Zig implementations until completion.
- Document the process.

# Notes on the Experience

My approach to reading the book has been to read a chapter away from the computer. Then once I'm fairly comfortable with the goals for that chapter, then I actually implement it. This was to avoid "mindlessly" porting code section by section. While mostly successful, I did trap myself a few times in an implementation approach that would have been better served once I saw how things evolved in later chapters.

## Tree Walk Interpreter

### Disclaimer
Jlox, or the tree walk interpreter, is implemented in Java and uses inheritance, polymorphism, interfaces and Java's garbage collector. This is of course at odds with the feature set of Zig so a balance must struck between matching the Jlox implementation versus what is considered to be good practice in Zig. Some choices made are surely objectionable (I found myself grumbling at the path I took multiple times) but attempting to match Jlox implementation provided obstacles and thus learning experiences. At some point in the future it may be fun to revisit the tree walk interpreter with a fully Zig oriented mindset.

### Notes

#### Java Objects
Jlox uses various containers and functions which deal with Objects. To match this in Zig an Object Union was created to mimic the behaviour. The primary data types Lox deals with: instances, callables, strings, booleans and doubles all become fields in a Union.

Initially this was implemented as
```zig
const Object = struct {
   value: ObjectData, // The union
   object_type: ObjectType, // Enum
}
```
If you are thinking this should have been a [Tagged Union](https://ziglang.org/documentation/master/#Tagged-union) then you are absolutely right and was changed to use just that once I learned about them.

#### Polymorphism and Fat Pointers
When all you have is a hammer, everything looks like a nail.
Jlox defines abstract base classes for Expr (expressions) and Stmt (statements), then for each has multiple concrete subclasses. I started this project during Zig 0.9's [Allocgate](https://pithlessly.github.io/allocgate.html) so fat pointers for polymorphism was very much on my mind. This was the approach I took ie)
```zig
/// Helper function to cast an opaque interface pointer to the proper type
fn castToConstSelf(comptime T: type, ptr: *const anyopaque) *const T {
    const alignment = @alignOf(T);
    const self = @ptrCast(*const T, @alignCast(alignment, ptr));
    return self;
}

pub const Expr = struct {
    impl: *const anyopaque,

    acceptFn: fn (*const anyopaque, *VisitorInterface) anyerror!void,

    pub fn accept(expr: *const Expr, visitor: *VisitorInterface) anyerror!void {
        try expr.acceptFn(expr.impl, visitor);
    }
};

pub const Assign = struct {
    const Self = @This();
    name: Token,
    value: Expr,

    pub fn init(name: Token, value: Expr) Self {
        return .{
            .name = name,
            .value = value,
        };
    }

    pub fn toExpr(self: *const Self) Expr {
        return .{
            .impl = @ptrCast(*const anyopaque, self),
            .acceptFn = accept,
        };
    }

    fn accept(ptr: *const anyopaque, visitor: *VisitorInterface) anyerror!void {
        const self = castToConstSelf(Self, ptr);
        try visitor.visitAssignExpr(self);
    }
};

// ... bunch more 
```

This injunction with Jlox's usage of the [Visitor Pattern](https://craftinginterpreters.com/representing-code.html#the-visitor-pattern) worked pretty well ... at least for the first few chapters then things got a bit "icky".

##### Icky
Everything was going great from Chapter 5 to Chapter 8 when I encountered
```java
      if (expr instanceof Expr.Variable) {
        Token name = ((Expr.Variable)expr).name;
        return new Expr.Assign(name, value);
      }
```
Up until this point everything was happy with just `Expr.accept()`. Now I need introspection on my types to cast them back from an `Expr` to whatever. As a workaround I ended up adding a `expr_type: ExprType` field to `Expr` and initializing it with the appropriate enum in the `toExpr()` calls. An active TODO is to revisit these structs and re-implement them with tagged unions and compare the ergonomics of both approaches.

##### Interfaces and Objects
Another area of friction was LoxCallables, an interface for Lox functions and classes. In Zig, I implemented these with fat pointers as well. Often LoxCallables would need to be passed around as the more generic Objects. So the conversion looked like `LoxFunction.toCallable() -> LoxCallable -> Object.initCallable()` which felt a bit clumsy. This also introduced extra mental load of which type I actually needed to be working with. For example if a LoxClass or LoxFunction needed to be stored in a std.StringHashMap(Object) had to go through the previous conversions, then converted back once fetched from the map.  This is definitely an area which could be improved.

##### Lifetimes
Creating a struct then a fat pointer interface to it introduces a coupling between the two. The interface has a pointer to the original struct which means it has to live longer than the interface itself. While this wasn't an issue due to blindly using the arena allocator, if I were to try to free memory more aggressively this would surely introduce use after free bugs.

#### Try Hard
I got in a nasty habit of adding `try` to almost every line. It was a slow knife. Initially I wasn't sure how best to handle the various errors, which resulting in many error sets being returned. Of course over time this compounded and grew. Once I finished the tree walk interpreter I started to go back and clean these up. Surprisingly (or not surprisingly) there were only a few functions that were actually error generation sites. Just by doing a little bit of error handling at these locations I was able to remove dozens of Error Unions. Going forward I'll resist the urge to be lazy.

#### Memory Management
(Or lack there of.) At the start of the program I setup an arena and destroy it when done. I'm admittedly ignoring the hard part of when to deallocate sections of the tree. For most Lox programs this is fine, however for something like the Fibonacci sequence going up to 40 uses a significant amount of RAM. An active TODO is to investigate this further.

#### Function Overloading
Jlox uses function overloading which isn't a big deal, however it indirectly caused the most time consuming bug of the experience. In Jlox when an Environment constructor is called, it can be either with or without a enclosing Environment argument.
```java
environment = new Environment(environment);
```
```zig
var environment = try self.allocator.create(Environment);
defer self.allocator.destroy(environment);
environment.* = Environment.init(self.allocator);
environment.enclosing = self.environment;
```
In one instance I forgot the following line
```zig
environment.enclosing = self.environment;
```
which caused Lox variables not to be resolved correctly. A simple mistake but took quite a while to track down.

# Related Zig Issues
Throughout the process I ran into a few Zig issues as well as a few proposals, if implemented, would be helpful.
## Bugs
* https://github.com/ziglang/zig/issues/4562, worked around but took a while to realize was a Zig issue.
* https://github.com/ziglang/zig/issues/6059

## Proposals
* https://github.com/ziglang/zig/issues/2473, for whatever reason I expected to be able to do this, and was surprised when I couldn't. Happy to see it accepted.