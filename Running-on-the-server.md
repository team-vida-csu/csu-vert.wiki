# Setting up the environment
If you have not already set up the environment to run csu-vert:

- Run `conda create -n vert python 3.11 -c conda-forge` to create your conda environment.
- Run `git clone https://github.com/team-vida-csu/csu-vert` to copy the project files to your local machine.

# Running the model
Once you've completed Setting up the environment:

- Run `git pull` to ensure that you can the most updated version of the code base installed.
- Run `conda activate vert` to start up the conda environment.
- Run `pip install -e ".[onnx]"` to install csu-vert application + dependencies.
- Ensure that your image folder has been properly loaded onto the server.
- Run `csu-vert infer --input *your_images" --output *your_output* --weights auto:unet-r34-5c@v0.1.2 --format onnx` 

Congratulations you have successfully run the csu-vert classification model. 