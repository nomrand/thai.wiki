### Create Classifier

    cascade = cv2.CascadeClassifier(***cascade xml***)

### Classify

    cascade.detectMultiScale(
        cvimage,
        scaleFactor=SCALE_FACTOR,
        minNeighbors=MIN_NEIGHBOR)