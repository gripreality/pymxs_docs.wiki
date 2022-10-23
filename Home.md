# Welcome to the pymxs_docs wiki!

As Autodesk refuses to create proper documentation for pymxs, I am going to be creating a user generated wiki for helping the 3DS Max community utilize this new library. I, like many of you have an affinity for both 3DS Max and Python and use both of these very powerful tools on a daily basis. Now that MaxPlus is defunct we need a way to move forward with the new tools. 

First and foremost, lets get pymxs running in Python. I am using the integrated Script Editor as my IDE for the time being as it seems to have an autofill that helps me find all of the new features of pymxs. 

Looking at some of the "sample" scripts Autodesk has provided it looks like the two things we need are pymxa and runtime (**from pymxs import runtime as rt**) && (**import pymxs as mx**).

    from pymxs import runtime as rt # pylint: disable=import-error
    import pymxs as mx # pylint: disable=import-error

# Page Index
1. [Home](https://github.com/gripreality/pymxs_docs/wiki/)
2. [Types Of Lights](https://github.com/gripreality/pymxs_docs/wiki/Types-of-Lights)