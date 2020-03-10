OpenCV must be ver4.0 or more

    qrDecoder = cv2.QRCodeDetector()
    # Detect and decode the qrcode
    data, bbox, rectifiedImage = qrDecoder.detectAndDecode(cvimage)
    if len(data) > 0:
        # Success
        return data
    return None
