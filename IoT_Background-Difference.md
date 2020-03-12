### initialize

    fgbg = cv2.bgsegm.createBackgroundSubtractorMOG()

### get difference (do every frame)

    fgbg.apply(frame)