One of the requirements for this project was to ensure that an executable was created that would execute the script and email all tutors their schedule. This page describes the _specific_ process used in our case.

## Setup
I used `auto-py-to-exe`. Install with:

```bash
pip install auto-py-to-exe
```

I had to edit my `Path` environment variable to include the script which can be found in the location where your Python is. 

## Creating `.exe`
Even after appending the `/Scripts/` directory to `Path`, I could not get the command `auto-py-to-exe` to work. Instead, I started up the GUI with:

```bash
python -m auto_py_to_exe.py
```

You will notice that the hyphens were changed to underscores because now we are running a Python script and hyphens aren't allowed.

From here, I made the following selections on the GUI:
* Choose the option for "One File"
* Choose the option for "Console-Based" - although "Window-Based" is nice for debugging purposes since the console will disappear immediately when there is an error which makes figuring out what the error is very tricky. 
* Do NOT be tempted to add files or folders - the executable will find them
* Select the "Settings" and modify the output path so it is the root directory of the project
* Click the button to convert to `.exe`

## Some Notes
1. This note is primarily to myself, but is important for others as well.

> If the executable doesn't work, there is likely a bug in the code NOT with the executable.

2. Creating an `.exe` on my Mac did not seem to work when I sent it over to my PC. Not sure if this is an OS issue or perhaps versions of Python or packages were different which caused problems. Best to create the `.exe` on whichever computer you plan to run the program on. 

## Resources
Some good articles and videos to consider:

### `pyinstaller`
I could use this package to create an `.exe`, but I never got the application to actually work.
* 📃 [Create Executable of Python Script using PyInstaller](https://datatofish.com/executable-pyinstaller/)
* 📺 [How to Convert any Python File to .EXE](https://www.youtube.com/watch?v=UZX5kH72Yx4)

### `auto-py-to-exe`
My personal recommendation and the package I used to successfully create my executable. The following two resources were created by the same author. The video is better since it includes a brief, but very important note on how to define your paths to files/directories in your project. 
* 📃 [How to Easily Convert a Python Script to an Executable File (.exe)](https://towardsdatascience.com/how-to-easily-convert-a-python-script-to-an-executable-file-exe-4966e253c7e9)
* 📺 [How to Easily Convert Any Python File (.PY) to .EXE](https://www.youtube.com/watch?v=jnUpSK3D3is)