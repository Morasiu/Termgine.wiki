# Get Started

## Create project

1. Create new console project.
   * You can use `dotnet new console`
2. Download Termgine dll from [HERE](https://github.com/Morasiu/Termgine/releases/download/ALPHA/Termgine.dll).
3. Add refrence to your console project.
   * Use Visual Studio or
   * Add this lines to `YourProject.csproj`
    ```
    <ItemGroup>
        <Reference Include="Termgine">
            <HintPath>Path/To/Termgine.dll</HintPath>
        </Reference>
    </ItemGroup>
    ```
4. Add `using Termgine` reference.
5. Create something great!
   
Note:
> You can email me (morasiu2@gmail.com) and I'll feature your project in **README**

### Demos 🎮

Check our [Demos](https://github.com/Morasiu/Termgine/tree/master/Project/Demos)!
## Build your project

1. Use `dotnet publish -c Release -r target_runtime` 
   Exmaple `dotnet publish -c Release -r linux-x64`
2. You will find your compiled files in
   `YourProjectDirectory/bin/Release/framework_version/target_runtime/publish/`
3. You can now pack your game, add some installation script and publish it!

> Feedback is welcome ;)