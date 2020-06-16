# Welcome to the scryber.core wiki!

Scryber is a great solution for developing PDF documents for your dotnet core applications. With full support for styles, binding to data sources and adaptive layout.

## Getting Started

The easiest way to start is to use the NuGet packages available here. 

* Console or UI Applications : [https://www.nuget.org/packages/Scryber.Core/](https://www.nuget.org/packages/Scryber.Core/)
* Dot Net MVC Applications : [https://www.nuget.org/packages/Scryber.Core.Mvc/](https://www.nuget.org/packages/Scryber.Core.Mvc/)

_(The MVC package simply adds a couple of controller extensions, to make it easy to generate your PDF to an action result, along with the latest core package)_

## Namespaces

A couple of namespaces are important to add to the top of your class file or controller.

`using Scryber.Components`

`using Scryber.Components.Mvc //for MVC applications.`

## Create A Document

