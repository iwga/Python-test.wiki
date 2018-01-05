
1. install virtualenv globally before you can use it `pip install --upgrade virtualenv`

2. go to your project directory `cd your-project`

3. create a virtualenv `virtualenv --python "c:\python27\python.exe" env`

4. activate the env `.\env\Scripts\activate`

5. Now you can install isolated packages `pip install xxx`

6. you can deactivate it `deactivate`

7. set up your sys.path using .pth file: https://stackoverflow.com/questions/10738919/how-do-i-add-a-path-to-pythonpath-in-virtualenv

8. os.environ["MKL_NUM_THREADS"] = "1"