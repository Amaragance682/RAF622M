# command for SSH key initialization:
ssh-keygen -t ed25519 -C "oss27@hi.is" -f ~/.ssh/jureca_key

# passphrase for that key:
123


# public key for Judoor:
ssh-ed25519
AAAAC3NzaC1lZDI1NTE5AAAAICv8wPU21WCHGCHJSf+Px8wE1GY7zZh1t2/gTnismJjm
oss27@hi.is


# DEEP testcluster entry
ssh -i $env:USERPROFILE\.ssh\jureca_key -o IdentitiesOnly=yes sigursteinsson1@deep.fz-juelich.de


# JURECA entry on unix -> $"wsl -d Unix"
ssh -i ~/.ssh/jureca_ed25519 sigursteinsson1@jureca.fz-juelich.de

# JURECA env activation
source /p/project1/training2600/$USER/envs/ml_eo_course/bin/activate

# JUERCA env kernel location
ml_eo_course    /p/home/jusers/sigursteinsson1/jureca/.local/share/jupyter/kernels/ml_eo_course


# run jupyter on JUERCA env
cd /p/project1/training2600/$USER/notebooks
jupyter lab --no-browser --port=8888


# python vers on JUERCA venv
/p/software/default/stages/2026/software/Python/3.13.5-GCCcore-14.3.0/bin/python




module --force purge
module load Stages/2026 GCCcore/14.3.0 Python/3.13.5
source /p/project1/training2600/$USER/envs/ml_eo_course/bin/activate

