Our goal is to maintain a code base that complies with the Pylint implementation of PEP 8, the Python style guide. New commits are expected to produce zero or a minimum number of linting messages while existing code will be gradually updated upon revision. Rule override is done inline locally on a line, class or file level, where the convention does not justify itself in the specific context.

## Profile
Linter: Pylint  
Configuration File: Default

## Setup
Besides CLI usage, Pylint is supported as plugins for many editors.
### Visual Studio Code
Add the following line to user or workspace setting:  
> "python.linting.enabled": true  
> "python.linting.pylintEnabled": true  
> "python.linting.pylintUseMinimalCheckers": false  

Follow prompts to install pylint if it is not already setup.

## Additional Tools
Formatter: [Autopep8](https://github.com/hhatto/autopep8)  
Refactoring Library: [Rope](https://github.com/python-rope/rope)

## Resources
[Pylint Official Site](https://www.pylint.org/)  
[Pylint Settings for VSCode](https://code.visualstudio.com/docs/python/linting#_pylint)