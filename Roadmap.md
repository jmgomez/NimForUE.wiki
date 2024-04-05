

### Roadmap
- [x] Bind Unreal Symbols via C++
- [x] POC for generating new UFuncs implemenation in Nim
- [x] Consume Nim in Unreal via auto generated FFI
- [x] Hot Reloading Windows
- [x] Hot Reloading MacOS
- [x] Debugging
- [x] Test Integration via Unreal Frontend
- [x] Cover most Unreal Reflected Types
- [x] Getter/Setters macro for UProps
- [x] Generate Nim definitions from Unreal Reflection system 
- [x] Being able to produce new UE types from Nim
- [x] Macro (pragma) for implmenting UFuncs in nim

    ```nim
        proc myFunc(strg: FString) : {. ufunc: params .}
            nimCodeHere
- [x] DSL for defining uFunctions in blocks

- [x] DSL for defining UStructs

    ```nim
        uStruct FMyNimStruct:
        (BlueprintType)
        uprop(EditAnywhere, BlueprintReadWrite):
            testField : int32
            testField2 : FString
        uprop(EditAnywhere, BlueprintReadOnly):
            param35 : int32    
    ```

- [x] DSL for defining UEnums

    ```nim
    uEnum EMyEnumCreatedInNim:
        (BlueprintType)
        ValueOne
        SomethingElse
        AnotherThing
    ```

- [x] DSL for defining delegates

    ```nim
        uDelegate FMyDelegate2Params(str:FString, param:TArray[FString])
        uDelegate FMyDelegateNoParams()
    ```

- [x] DSL for defining UClasses

    ```nim
        uClass MyClass of UObject = 
            (Blueprintable, BlueprintType)
            uprops(EditAnywhere, BlueprintReadOnly)
                myProp : FString
                myProp2 : int32
            uprops(MoreParams..)
                ...
                More props
            ufuncs(BlueprintCallable):
                proc testStatic() {.static.} = 
                    UE_Log "Test static2"
                    regularNimFunction()

                proc tick(deltaTime:float)  = 
                    UE_Warn "Im ticking"
                
                proc beginPlay() = 
                    regularNimFunction()

                proc setColorInEditor() {.CallInEditor.} = 
                    self.setColorByStringInMesh("(R=0,G=0,B=1,A=1)")
                    testStatic()
            ufuncs(BlueprintCallable, BlueprintPure):
                proc getSalute() : FString = "Hello World"
                proc addTwoNumbers(a, b : int ) : int = a + b
    ```
- [x] Being able to emit most used FProperties

- [x] Being able to emit any type into UE with hotreload

- [x] Allow to define constructors on UObjects

- Non Editor Builds (Manual)
    - [x] Make builds work on Windows 
    - [x] Make builds work on MacOS 
    - [x] Make builds work ok iOS
    - [x] Make builds work on Android/VR Mobile Devices like Oculus Quest 
- [x] Non editor builds should be statically linked
- [x] Automatise non editor builds
- [x] Support reflected interfaces (UInterfaces) in uClasses
- [x] Inheritance in UStrucs. 
- [x] Virtual Functions support on UObjects. At this point, the C++ integration will be complete and you will be able to do anything that you can do in C++.
- [x] Support for multiple inheritance in uClasses so C++ interfaces can be implemented.
- [x] Experimental NimVM integration (No comp time for small changes/Runtime code execution)
- [ ] Improve Debugger
  - [x] Keep the debugger hook after hot reloading
  - [ ] Research if it's possible to have a better mapping on the Nim types.
- [ ] Test Nim code that consumes Unreal Code without starting the editor. 
- [x] ~REPL~ Scratchpad file with automatic hot reload.
- [ ] Editor Extension for auto completation on the DSL
- [x] NUE module system




