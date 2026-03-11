{\rtf1\ansi\ansicpg1252\cocoartf2867
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;\f1\froman\fcharset0 Times-Roman;}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;\red255\green255\blue255;\red255\green255\blue255;
}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;\cssrgb\c100000\c100000\c99971;\cssrgb\c100000\c100000\c99985;
}
\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Mini Project 2 - Part 2\
\
# Description\
This folder contains Part 2 of Mini Project 2.\
\pard\pardeftab720\sa240\partightenfactor0

\f1 \cf2 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec3 In project 1B, you trained a small neural network to classify emotions of a single subject from the "Emotion Recognition and using EEG and Computer Games" dataset. The task for project 2B is to train several bigger models on the full dataset, utilizing the computational capabilities of FABRIC.\
\
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0 \cf0 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 # Instructions\

\f1 \cf2 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec3 \
\pard\pardeftab720\sa240\partightenfactor0
\cf2 1. Set up a FABRIC node with an appropriate number of CPU cores and at least 10 GB of storage. Set up a conda environment like you did for project 1B and transfer the code you developed in Experiment 2.\
2. Take a quick look at the full dataset on Kaggle: https://www.kaggle.com/datasets/wajahat1064/emotion-recognition-using-eeg-and-computer-games/data .  You can view the dataset's files in the "Data Explorer" panel on the right. The dataset has 28 subjects labeled S01, S02, etc., and each subject has multiple data folders. The data you need for trading is located at (Subject label)/Preprocessed/.csv format/. You can find the information on which file corresponds to which emotion in the dataset's description on Kaggle.\
3. Download the dataset to your FABRIC node. Note that the dataset occupies 2.4 GB.\
4. Modify your code from Experiment 2 in the following way. Add code for reading and preprocessing the full dataset. Train and test the model. Add functionality to record train and test accuracy and train and test runtime. \
5. Starting from the architecture of Experiment 2, systematically increase the size of the network (by increasing the number of layers and/or layer size) and record train and test accuracy and runtime. Try at least 5 increments and make sure you observe an increasing trend in runtime. Collect the recorded accuracy and runtime in a table.\strokec4 \
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0 \cf2 \kerning1\expnd0\expndtw0 \outl0\strokewidth0 \
\cf0 \
\
\
\
}