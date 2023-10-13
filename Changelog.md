## v0.9.0

#### Bind `this` to a `Il2Cpp.ValueType`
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

#### Use `@ts-ignore`
If you override a method implementation and specify types for any of its parameters, you now must tell the TypeScript compiler to stop complaining. \
Setters cannot have generics, and TypeScript complains if we try to narrow down an union type, sadly. And I don't want to use `any`.

#### Add `Il2Cpp.Class::isStruct`
A property to determine whether the class is a `struct`.
```ts
Il2Cpp.perform(() => {
    const MyClass: Il2Cpp.Class = ...;
    console.log(MyClass.isStruct); // shortand for MyClass.isValueType && !MyClass.isEnum
});
```

#### Add `Il2Cpp.ValueType::method`
You can now invoke methods against value types, without having to box them! **Keep in mind only struct methods can be invoked without boxing.**
```ts
Il2Cpp.perform(() => {
    const Vector2 = Il2Cpp.domain.assembly("UnityEngine.CoreModule").image.class("UnityEngine.Vector2");
    const vec = Vector2.new().unbox(); // unbox immediately
    vec.method(".ctor").invoke(12, 34); // no boxing!
    console.log(vec); // no boxing!
});
```

#### Add `Il2Cpp.Object::monitor`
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

#### Drop `Il2Cpp.Object::enter`

Superseded by `Il2Cpp.Object.Monitor::enter`
```ts
Il2Cpp.perform(() => {
    const object = Il2Cpp.string("hello").object;
    
    // old
    object.enter();      

    // new
    object.monitor.enter();
});
```

#### Drop `Il2Cpp.Object::exit`

Superseded by `Il2Cpp.Object.Monitor::exit`

#### Drop `Il2Cpp.Object::pulse`

Superseded by `Il2Cpp.Object.Monitor::pulse`

#### Drop `Il2Cpp.Object::pulseAll`

Superseded by `Il2Cpp.Object.Monitor::pulseAll`

#### Drop `Il2Cpp.Object::tryEnter`

Superseded by `Il2Cpp.Object.Monitor::tryEnter`

#### Drop `Il2Cpp.Object::tryWait`

Superseded by `Il2Cpp.Object.Monitor::tryWait`

#### Drop `Il2Cpp.Object::wait`

Superseded by `Il2Cpp.Object.Monitor::wait`