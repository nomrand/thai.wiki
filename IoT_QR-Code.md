# OpenCV (Only for ver4.0)
`
    qrDecoder = cv2.QRCodeDetector()
    # Detect and decode the qrcode
    data, bbox, rectifiedImage = qrDecoder.detectAndDecode(cvimage)
    if len(data) > 0:
        # Success
        return data
    return None
`