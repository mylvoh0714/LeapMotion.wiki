<h3>LEAP_TRACKING_EVENT</h3>

```c
typedef struct _LEAP_TRACKING_EVENT {
  
  LEAP_FRAME_HEADER info;
  int64_t tracking_frame_id; // identifier for tracking frame
  uint32_t nHands; // Number of hands
  LEAP_HAND* pHands; // Pointer to the array of hands
  float framerate; // tracking frame rate. (hertz)
} LEAP_TRACKING_EVENT;
```

<h3>LEAP_HAND</h3>

```c
typedef struct _LEAP_HAND {
  uint32_t id; // unique ID for a hand
  uint32_t flags; // reserved for future use
  eLeapHandType type; // left hand or right hand
  float confidence; // How confident we are with a given hand pos. Not currently used
  uint64_t visible_time; // the total amount of time this hand has been tracked, in msec
  float pinch_distance; // distance between index finger and thumb
  float grab_angle; // The average angle of fingers to palm.
  float pinch_strength; // The normalized estimate of the pinch pose
  float grab_strength; // The normalized estimate of the grab hand pose
  LEAP_PALM palm;
  /* The fingers of this hand. */
  union {
    struct {
      LEAP_DIGIT thumb;
      LEAP_DIGIT index;
      LEAP_DIGIT middle;
      LEAP_DIGIT ring;
      LEAP_DIGIT pinky;
    LEAP_DIGIT digits[5];
  };
  LEAP_BONE arm;
} LEAP_HAND;
```

<h3>LEAP_PALM</h3>

```c

```