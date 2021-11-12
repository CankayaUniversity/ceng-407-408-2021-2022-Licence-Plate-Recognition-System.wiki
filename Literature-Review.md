## Abstract

License Plate Recognition System offers a solution that has been needed in recent years and where necessary steps can be taken for the operation of an efficient smart transportation network. Due to the rapid increase in vehicles, it has become a necessity for traffic control management. The main purpose of the License Plate Recognition System is for traffic monitoring and security purposes. License plate recognition uses image processing techniques or OCR techniques and edge detection technology to detect characters on license plates. The model consists of three modules: vehicle detection module, license plate segmentation module and recognition module. The license plate identification system is used in various fields such as police forces, military areas, traffic control and security. By using the License Plate Recognition System, we aim to determine the vehicle brand, model, colour and type to be used in areas such as keeping city entrances and exits under control, city security, and installing smart traffic systems, by using image processing and deep learning methods.


***

# 1. Introduction

License Plate Identification System is a method that is frequently used in the identification of vehicles, in parking lots, in urban areas and in places where security is important such as road cameras. A license plate identification system is used to uniquely identify a vehicle. License Plate Recognition system plays an important role in many applications such as electronic payment system (toll payment and parking fee payment), stolen car finding, traffic surveillance. For example, in parking, plates are used to calculate the parking time. When a vehicle enters the door, the license plate is automatically recognized and recorded. When leaving, the license plate is re-recognized and compared to the registered license plates. The time difference is used to calculate the parking fee. License Plate Recognition System is a useful and versatile system as it is automatic.
Various researchers have suggested various techniques for each step, and an individual technique has its positives and negatives. The license plate recognition method includes three main steps. This is the zone of removal of interest, removal of license plate numbers and character recognition. Below is the block diagram for the plate system in Figure 1.


Figure 1 Block diagram of License Plate Recognition

License plate recognition is provided through the ANPR instrument program. Images captured using cameras show the printout of the license plate. The basic job of ANPR is to read and open the license plate. ANPR is also called ALPR (Automatic License Plate Recognition). The software of this system creates a record of all license plates which it interprets with all relevant data such as date, time and GPS location. It uses OCR technology to recognize the characters of number plates. License Plate Recognition is an important process of automated parking. It will be a feature expected by industry demand for higher commercial parking management projects in smart city areas. It has also been used for security purposes in toll collection systems, traffic control, gas stations and many other exploration opportunities. Intelligent Transportation Systems play a leading role in facilitating smart cities due to its many applications such as highway surveillance, city logistics and traffic law enforcement, and more. [1]
With the License Plate Recognition System, our goal is to determine the license plates of vehicles using image processing methods such as character and segmentation. We aim to determine the characteristics such as the type, type, size and color of the vehicles by using the determined plates. In addition, we aim to use the deep learning method using different vehicle images and datasets of the TensorFlow library in order to be accurate and realistic when defining the license plates in the License Plate Identification System.


***

# 2. History of Licence Plate Recognition System

The History of ANPR is considerably longer than most people realise. Because of its prolific use in more recent years for a broad range application such as traffic studies, access control and parking, many people, if asked, would guess at it being an invention belonging to this millennium. The history of ANPR stretches into the last century as it was invented in 1976 in the UK at what was then known as the Police Scientific Development Branch (PSDB) (now titled Home Office Scientific Development Branch) and early systems were developed for use from 1979. [2]

Earlier prototypes were premature with low accuracy readings and only functioned under restrictive laboratory conditions that made real world application nearly impractical. Moderate improvements were made and working models were implemented a few years later in Wokingham, England. This subsequently led to the successful development of commercial contracts and applications for early adopter usage. While still crude, with an accuracy that averaged below 60%, the technology was state of the art during its time. 
Several decades later, the technology has greatly evolved and prior limitations incurred from vehicle speed, light fluctuation, angular skew, character segmentation and recognition have been solved with today's algorithm technology. Additionally, prior cost prohibitive fees have made way for more reasonably priced implementations allowing application to thrive in multiple industries. [3]


***

# 3. Previous Works 

Several studies and work has been carried out earlier. In [4], a deep learning model is created to recognize the number plate using the dataset made by them. They used TensorFlow framework with the Keras deep learning library. Since the images were taken from the real time background, they carried out several image processing techniques. After these preparations, the CNN model is trained using the images. In [5], an automatic number plate recognition system using machine learning approach is developed. They got the input from an Infrared camera followed by contrast enhancement and noise reduction as pre-processing steps. 

Then they localized the number plate in the image by finding out the Region of Interest (RoI). After that, contour tracing is applied to get the salient features of the image. Then Edge detection is done to find out the edges of the characters in the number plate. Finally, segmentation is applied to separate the characters. The individual characters are recognized using pattern matching by Artificial Neural Networks (ANN). The basic steps in ANPR include vehicle Image capture, number plate detection, Character segmentation and Character recognition. 
For number plate detection the factors such as plate size, plate location, plate background and screw must be considered. It is followed by character recognition which is usually done by Artificial Neural Networks, template matching or Optical Character Recognition (OCR) techniques. [6]


***
