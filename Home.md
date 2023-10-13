## Philosophy

Every release is a potential breaking one: I constantly add, move and delete things. \
I'm not chaotic on purpose, but I won't hesitate in messing things up if I find a better solution than the current one; mental order, harmony and coherence are the absolute priorities.

## Q&A

**I don't know programming, but I want to hack my (not so) favorite game. Can I use this?** \
You'll have a hard time, sorry!

**I know programming, but I don't know Frida. Can I use this?** \
Of course, but you must comprehend what [Frida](https://frida.re) is and what it does first.

**I want to know more about Il2Cpp. How (and why) does this work?** \
I'm not the correct person for this! I still don't know how a lot about Il2Cpp, unfortunately. Almost everything you see here is the result of a _trial-and-error_ approach, other than a little source code lecture. 

**Where's the documentation?** \
I will only provide snippets for the most common scenarios - I won't cover **every** single property/method possible. \
My advice is to read the source code, it's simple, short and way more readable than any C code you ever had to deal with - _I hope_. \
I also recommend playing around with a good text editor with TypeScript support.

## Changelog

### v0.9.0

- Bind `this` to a `Il2Cpp.ValueType`: \
  Historically, when overriding a method implementation, `this` was either a `Il2Cpp.Class` (in case of static methods) or a `Il2Cpp.Object` (in case of instance methods).

  In the following example, we are trying to hook `UnityEngine.Rect::get_x` (an instance method of a **struct**), so we write:
  ```ts
  Il2Cpp.perform(() => {
      const Rect = Il2Cpp.domain.assembly("UnityEngine.CoreModule").image.class("UnityEngine.Rect");
  
      Rect.method<number>("get_x").implementation = function (this: Il2Cpp.Object): number {
          console.log(this);
         return this.method<number>("get_x").invoke();
      };
  });
  ```
  However, if you run this code on Unity < 2017.x.x (?) or > 2021.2.0, you'll get an access violation error. In fact, in those versions, **struct methods are expected to receive structs** (or unboxed objects), not pure objects.
  (struct methods are those methods that are **definited** within a **struct** class definition!)

  To address this issue, struct methods now bind `this` to `Il2Cpp.ValueType`, **always**:
  ```ts
  Il2Cpp.perform(() => {
     const Rect = Il2Cpp.domain.assembly("UnityEngine.CoreModule").image.class("UnityEngine.Rect");
    
      // @ts-ignore
      Rect.method<number>("get_x").implementation = function (this: Il2Cpp.ValueType): number {
          console.log(this);
          return this.method<number>("get_x").invoke();
      };
  });
  ```

  Keep in mind the difference between an unboxed object and a object is the former **is just a pointer to raw data**, whereas the latter **is a pointer to an header** (containing a reference to its class) **plus the raw data**. \
  In code:
  ```ts
  Il2Cpp.perform(() => {
      const Rect = Il2Cpp.domain.assembly("UnityEngine.CoreModule").image.class("UnityEngine.Rect");
    
      const rect = Rect.new();

      assert(rect.handle.add(Il2Cpp.Object.headerSize).equals(rect.unbox().handle));
  });
  ```
  In other words, unboxing an object simply returns its handle *plus* the object header size.

- Use `@<!-- -->ts-ignore`: \
  If you override a method implementation and specify types for any of its parameters, you now must tell the TypeScript compiler to stop complaining. \
  Setters cannot have generics, and TypeScript complains if we try to narrow down an union type, sadly. And I don't want to use `any`.

- Add  `Il2Cpp.Class::isStruct`: \
  A property to determine whether the class is a `struct`.
  ```ts
  Il2Cpp.perform(() => {
      const MyClass: Il2Cpp.Class = ...;
      console.log(MyClass.isStruct); // shortand for MyClass.isValueType && !MyClass.isEnum
  });
  ```

- Add  `Il2Cpp.ValueType::method` and `Il2Cpp.ValueType::tryMethod` : \
  You can now invoke methods against value types, without having to box them! **Keep in mind only struct methods can be invoked without boxing.**
  ```ts
  Il2Cpp.perform(() => {
      const Vector2 = Il2Cpp.domain.assembly("UnityEngine.CoreModule").image.class("UnityEngine.Vector2");
      const vec = Vector2.new().unbox(); // unbox immediately
      vec.method(".ctor").invoke(12, 34); // no boxing!
      console.log(vec); // no boxing!
  });
  ```

- Add  `Il2Cpp.Object::monitor`: \
  An object to incapsulate synchronization-related methods. These methods are rarely used, so I decided to move them away from `Il2Cpp.Object` to avoid clogging more significant APIs.
  ```ts
  Il2Cpp.perform(() => {
      const object = Il2Cpp.string("hello").object;
      
      // old
      object.enter();      

      // new
      object.monitor.enter();
  });
  ```

- Drop  `Il2Cpp.Object::enter`, `Il2Cpp.Object::exit`, `Il2Cpp.Object::pulse`, `Il2Cpp.Object::pulseAll`, `Il2Cpp.Object::tryEnter`, `Il2Cpp.Object::tryWait` and `Il2Cpp.Object::wait`: \
  Superseded by `Il2Cpp.Object.Monitor::enter`, `Il2Cpp.Object.Monitor::exit`, `Il2Cpp.Object.Monitor::pulse`, `Il2Cpp.Object.Monitor::pulseAll`, `Il2Cpp.Object.Monitor::tryEnter`, `Il2Cpp.Object.Monitor::tryWait` and `Il2Cpp.Object.Monitor::wait`, respectively.
  ```ts
  Il2Cpp.perform(() => {
      const object = Il2Cpp.string("hello").object;
      
      // old
      object.pulseAll();      

      // new
      object.monitor.pulseAll();
  });
  ```