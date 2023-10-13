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

## v0.8.7

#### Add  `IL2CPP_MODULE_NAME`
A variable to override the default module name where IL2CPP exports should be searched into. It's for advanced use cases. 
```ts
(gloablThis as any).IL2CPP_MODULE_NAME = "whatever";

Il2Cpp.perform(() => {
    // ...
});
```

#### Add  `IL2CPP_UNITY_VERSION`
A variable to set/override the Unity version for when it cannot be detected automatically. It's for advanced use cases.
```ts
(gloablThis as any).IL2CPP_UNITY_VERSION = "2019.2.3f1";

Il2Cpp.perform(() => {
    console.log(IL2CPP_UNITY_VERSION); // 2019.2.3f1
});
```

#### Add  `IL2CPP_EXPORTS`
A variable to specify IL2CPP exports providers. It's for advanced use cases, for instance when some IL2CPP exports are stripped/hidden/renamed and cannot be detected automatically.
```ts
declare global {
    let IL2CPP_EXPORTS: Record<string, () => NativePointer>;
}

IL2CPP_EXPORTS = {
    il2cpp_image_get_class: () => Il2Cpp.module.base.add(0x1204c),
    il2cpp_class_get_parent: () => {
        return Memory.scanSync(Il2Cpp.module.base, Il2Cpp.module.size, "2f 10 ee 10 34 a8")[0].address;
    },
};

Il2Cpp.perform(() => {
    // ...
});
```

#### Improve and fix some annoyances related to native modules hooking

## v0.8.3

#### Add  `Il2Cpp.Class::generics`
A property to get the generics of a class, so that you can quickly inflate another `Il2Cpp.Class` or a `Il2Cpp.Method` using the same types.
Thanks, @Flechaa!
```ts
Il2Cpp.perform(() => {
    const SystemObject = Il2Cpp.corlib.class("System.Object");
    const SystemAction = Il2Cpp.corlib.class("System.Action`1");
    const SystemActionObject = SystemAction.inflate(SystemObject);
    
    console.log(SystemObject.generics); // []
    console.log(SystemAction.generics); // [T]
    console.log(SystemActionObject.generics); // [System.Object]
});
```

#### Add  `Il2Cpp.Method::generics`
A property to get the generics of a method, so that you can quickly inflate another `Il2Cpp.Method` or a `Il2Cpp.Class` using the same types.
Thanks, @Flechaa!
```ts
Il2Cpp.perform(() => {
    const SystemArray = Il2Cpp.corlib.class("System.Array");
    
    console.log(SystemArray.method("CreateInstance").generics); // []
    console.log(SystemArray.method("AsReadOnly").generics); // [T]
    console.log(SystemArray.method("AsReadOnly").inflate(SystemArray).generics); // [System.Array]
});
```

#### Drop `Il2Cpp.Class::genericParametersLength`
Superseded by `Il2Cpp.Class::generics`.

#### Drop `Il2Cpp.Method::genericParametersLength`
Superseded by `Il2Cpp.Method::generics`.

## v0.8.2

Here we are with a new, small release.

#### Early instrumentation

You might have been in a scenario were you wanted to trace a set of methods during the startup of the target process. Unfortunately, due to how `Il2Cpp::perform` and the internal `Il2Cpp::initialize` were designed, you might not have found what you were looking for.

In fact, `Il2Cpp::perform` always tried to execute the given block on the thread it was called from (e.g. the Frida's one). It means that it was not possible to execute the given block in a **blocking fashion**: the main thread was able to perform possibly a lot of method calls and `frida-il2cpp-bridge` had no chance to catch them.

I'm thrilled to announce **early instrumentation is now possible** - just pass `"main"` to `Il2Cpp::perform`:
```ts
Il2Cpp.perform(() => {
    // code here
}, "main");
```
The `"main"` flag has a double function:
- If IL2CPP has not been initialized yet, your code is executed right after `il2cpp_init`, so that the rest of the original execution flow is resumed only after your callback. For instance, you now have all the time to set up your `Il2Cpp::Tracer`.
- If IL2CPP has already been initialized, your code is just scheduled on the main thread - i.e. a shorthand for:
  ```ts
  Il2Cpp.perform(() => {
      Il2Cpp.mainThread.schedule(() => {
          // code here
      });
  }, "free");
  ```

In other words, the `"main"` flag ensures the given callback is executed on the main thread.

#### Better `Il2Cpp::perform` flag names

The second optional `Il2Cpp::perform` parameter now accepts:
-   `"free"` (*it was `"always"`*) immediately detaches the caller thread after executing the given block;
-   `"bind"`  (*it was `"lazy"`*) (*default*) detaches the caller thread only when the script is going to be reloaded or destroyed
-   `"leak"` (*it was `"never"`*) never detaches the caller thread explicitly.
-  `"main"` (*new*):  ensures the given callback is executed on the main thread.

#### Drop `Il2Cpp.Thread::schedule::delayMs`
It relied on Frida's `setTimeout`, which schedules the callback on the Frida's thread. It didn't play well with our threading model.
