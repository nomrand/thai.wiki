[Instruction](https://circuitdigest.com/microcontroller-projects/optical-character-recognition-ocr-using-tesseract-on-raspberry-pi)

# install Tesseract

    sudo apt-get install tesseract-ocr
    pip install pytesseract

Copy Thai Language data from [site](https://github.com/tesseract-ocr/tessdata)

    cp tha.traineddata /usr/share/tesseract-ocr/4.00/tessdata/

# Call

    import cv2
    import pytesseract
    pytesseract.image_to_string(image, config='-l tha+eng')