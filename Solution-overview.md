The following package diagram explains the solution overview of all assemblies and its dependencies.

![image](https://user-images.githubusercontent.com/35541212/113522127-7aa5f500-959e-11eb-8b9f-39d34fe0d069.png)

# Platforms

The platforms package is basically a directory which includes executable projects. <br/>
This folder includes two platform projects:
- Idle.Android
- Idle.iOS <br/>
This projects have to reference Xamrarin.Forms. <br/>


# Idle

This assembly is used to initialize and load the application. <br/>
In other words to bootstrap the app. <br/>
This project has to reference Xamarin.Forms. <br/>

# Idle.Views

In this assembly everything which is UI related is located. <br/>
This includes: Views, Pages, CustomControls, Converters, Behaviors, ... <br/>
This project has also to reference Xamarin.Forms. <br/>

# Idle.Logic

This project is used to define the logic. <br/>
Services and ViewModles are defined in this assembly. <br/>
This layer also acts as a glue between the Idle.View and the Idle.DataAccess. <br/>
It is important that this project should not reference Xamarin.Forms. <br/>

# [Idle.DataAccess](https://github.com/tatapuchi/Idle-Developer/wiki/DataAccess)

This layer defines all Models and the logic for data persistence such as Repositories. <br/>
The Models should not define any logic. <br/>
The project reference count to other assemblies should be very minimal. <br/>
It is important that this project should not reference Xamarin.Forms. <br/>

# Idle.Framework

This assembly is used as a shared resource for all other assemblies. <br/>
It should have no references to other projects and should also not reference Xamarin.Forms. <br/>
Common resources can be put here such as, files, images, resx files,... <br/>

# Tests

This package is basically a directory where all test projects are located. <br/>


