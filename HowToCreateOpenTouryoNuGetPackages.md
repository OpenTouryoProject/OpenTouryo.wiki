# Steps for creating NuGet packages of Open Touryo
- Compiled the steps for creating NuGet packages of Open Touryo.
- Audience
  - Developer who create and register NuGet packages of Open Touryo.
  - Or person who constructs NuGet private repository and operates separately.
- This is a English page. Click [here](./CreateNuGetPackage.ja) for Japanese version of this file.

## Build

### deployment
- See below url  
https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/  
push **[Download ZIP]** button.

- See below url  
https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/root/  
deploy this to **"C:\root"**.

### Running the build
Build using the following 3_Build_NuGet_netxx.bat file.

https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/root/programs/CS
- 3 _ Build_NuGet_net 45. Bat
- 3 _ Build_NuGet_net 46. Bat
- 3 _ Build_NuGet_net 47. Bat
- 3 _ Build_NuGet_netstd 20. Bat

## Packaging

### deployment
- Since the build output will be output the to Build_netxx folder,
https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/root/programs/CS/Frameworks/Infrastructure
  - Build_net 452
  - Build_net 46
  - Build_net 47
  - Build_netstd 20
- deploy it to the corresponding netxx folder below.
https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/root/programs/CS/NuGet/in
  - net 452
  - net 46
  - net 47
  - netstandard 2.0

### Running packaging
- When deployment is completed, execute the following bat file and package it.
https://github.com/OpenTouryoProject/OpenTouryo/blob/develop/root/programs/CS/NuGet/_NuGetPack.bat
  - At this time, Do maintenance such as version information of each *.nuspec file.
  - Also, match the version information of AssemblyInfo file with the above version information.  
(For .NET Standard, set version information in *.csproj file)
- The NuGet package is output to the following folder.
https://github.com/OpenTouryoProject/OpenTouryo/tree/develop/root/programs/CS/NuGet/out
  - pp  
The folder in which "primary nupkg" is output.
  - sp  
The folder in which "nupkg nupkg" is output.

## Push the package
The following steps are carried out when pushing to the server.  
(It is not necessary when deploying it on a local package source such as file sharing.)

### Push Primary Package to NuGet Server
- Set the NuGet API key in the following bat file,  
https://github.com/OpenTouryoProject/OpenTouryo/blob/develop/root/programs/CS/NuGet/out/pp/_NuGetPush.bat

- Run the bat file and push it to the NuGet server.

### Push SymbolPackage to Symbol server
- Set the API key of NuGet In the following bat file,  
https://github.com/OpenTouryoProject/OpenTouryo/blob/develop/root/programs/CS/NuGet/out/sp/_NuGetPush.bat

- Run the bat file and push it to the Symbol server.