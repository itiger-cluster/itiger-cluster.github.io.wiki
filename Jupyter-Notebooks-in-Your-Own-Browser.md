
## Introduction

Jupyter Notebooks are a great tool for data science tasks. If you prefer to run your notebooks in your own browser, read below!

---

<h4>(Recommended) Creating a Python Virtual Environment</h4>

Before moving on, make sure you have read the previous tutorial on setting up the environment for a jupyter notebook. The point of divergence (i.e. the point where you decide whether to access the jupyter notebook through the virtual desktop or through your own browser) is listed in the bash file below.
```
#!/bin/bash
#SBATCH --cpus-per-task=1
#SBATCH --mem=10G
#SBATCH --time=1-00:00:00
#SBATCH --gres=gpu:1
#SBATCH --partition=agpuq

#module load nvhpc/23.11
#module load cuda/12.3
module load python/3.12.1

. ~/pythonGPU/bin/activate

echo "*** Starting Jupyter on: "$(hostname)
jupyter-notebook --no-browser --ip=0.0.0.0 --port 11111 #note that the port number doesn't have to be 11111, but it is best for simplicity
```

Once running, you should see a new .out file. Open it up, and you should see something like this:


<p align="center">
<img src="https://itiger-cluster.github.io/assets/img/jupyter_notebook_runs-1400.webp">
</p>

## Accessing your Jupyter Notebook

Now that we have the instance running, we need to open a new terminal and type in the following command, adjusted to your specific username and selected port number:

`ssh -t -t username@itiger.memphis.edu -L 8888:localhost:8888 ssh itiger01 -L 8888:localhost:11111`

Once this occurs, you'll see that we've logged in to the `itiger01` node. This is good--now, open a browser of your choice and enter `localhost:8888` in the search bar. You should see this:




<p align="center">
<img src="https://itiger-cluster.github.io/assets/img/token_jupyter-1400.webp">
</p>

Find the `[JOBNAME].error` file in the directory where you started the jupyter notebook. Read the contents and you should see the sentence  "Or copy and paste one of these URLs:"--below them are two URLS. Everything after the token= is your token. Copy that string and paste it into the jupyter notebook tab in `localhost:8888`.

You should now have access to your jupyter notebook in the browser! How convenient and easy was that?


 > Don't forget to close your jupyter notebook instance when you are done. You can do this by running `scancel [your job id]` in the terminal.
