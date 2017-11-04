Welcome to the NameSorterAssessment wiki!



# Name Sorter Library

Assuming you have the Open Practice project setup as described in the main readme.md you will be ready to build and run the name-sorter demo and tests

## Running the sorter demo

```sh
dotnet build
chmod a+x OpenPractice/Demos/name-sorter/bin/Debug/netcoreapp2.0/name-sorter.dll
./OpenPractice/Demos/name-sorter/bin/Debug/netcoreapp2.0/name-sorter.dll <file-to-sort>.txt
```



# Helping out

So you want to sort names, you've come to the right place.

## running the tests

To run all tests use:

```sh
dotnet test
```

To run only the Name Sorter tests run:
```sh
dotnet test OpenPractice.Tests/Libs/NameSort/Unit/
dotnet test OpenPractice.Tests/Libs/NameSort/Integration/
dotnet test OpenPractice.Tests/Libs/NameSort/Stress/
```

## Continuous Integration

NameSort has a CI pipeline setup at Semaphore: https://semaphoreci.com/puzzleduck/namesorterassessment/

[![Build Status](https://semaphoreci.com/api/v1/puzzleduck/namesorterassessment/branches/master/badge.svg)](https://semaphoreci.com/puzzleduck/namesorterassessment)
