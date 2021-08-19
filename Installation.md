# Installation
Please install Python 3 in the first place. 


Windows:
~~~cmd
git clone https://github.com/HarryXD2018/3DPainter.git
cd 3DPainter
pip install -r requirements.txt    % or create a virtual environment first %
powershell -o hand_landmark_cpu.pbtxt https://github.com/google/mediapipe/blob/master/mediapipe/modules/hand_landmark/hand_landmark_cpu.pbtxt
type nul>trace.txt
mkdir output
python 3DPainter.py
~~~

Ubuntu: (Haven't tested yet)
~~~cmd
git clone https://github.com/HarryXD2018/3DPainter.git
cd 3DPainter
pip3 install -r requirements.txt    % or create a virtual environment first %
wget -c https://github.com/google/mediapipe/blob/master/mediapipe/modules/hand_landmark/hand_landmark_cpu.pbtxt
touch trace.txt
mkdir output
python3 3DPainter.py
~~~

# Voice Control Service
To enable voice control service, you need to follow this instruction:
1. Register an MS Azure account. 
2. Deploy voice control service **for free.** [LINK](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/speech-api/)
3. Get your `speech key` and `region`, then save them at `azure_key.txt` at the project file. 

To make sure the service is enabled, run `Painter.py`. If line `Using sdk from <your region>` is printed, the service is activated successfully. 


