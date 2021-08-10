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


