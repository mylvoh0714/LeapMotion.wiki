모든 CallbackSample.c , PollingSample.c, ImageSample.c, GLUTSample.c ...의 Sample Code들은  
ExampleConnection.c의 전처리를 요구함. 즉, ExampleConnection.h 를 포함함  
ExampleConnection에는 LeapC message pump를 service하는 코드를 담고 있다.   
쉽게 말하면 연결을 위한 최소 설정 등이 구현되어 있으며, thread설정을 위한 코드도 들어있다.

우선 CallbackSample.c의 실행동작을 보자.   
  
## [CallbackSample.c]

```c
In CallbackSample.c

int main(int argc, char** argv) {
  //Set callback function pointers
  ConnectionCallbacks.on_connection          = &OnConnect;
  ConnectionCallbacks.on_device_found        = &OnDevice;
  ConnectionCallbacks.on_frame               = &OnFrame;
  ConnectionCallbacks.on_image               = &OnImage;
  ConnectionCallbacks.on_point_mapping_change = &OnPointMappingChange;
  ConnectionCallbacks.on_log_message         = &OnLogMessage;
  ConnectionCallbacks.on_head_pose           = &OnHeadPose;

  connectionHandle = OpenConnection();
  {
    LEAP_ALLOCATOR allocator = { allocate, deallocate, NULL };
    LeapSetAllocator(*connectionHandle, &allocator);
  }
  LeapSetPolicyFlags(*connectionHandle, eLeapPolicyFlag_Images | eLeapPolicyFlag_MapPoints, 0);

  printf("Press Enter to exit program.\n");
  getchar();

  DestroyConnection();

  return 0;
}
```
우선 중심이 되는 code부터 살펴보면``` connectionHandle = OpenConnection(); ``` 에서   
ExampleConnection.h의 OpenConnection()이 실행이 되고, 차례대로 함수를 타고 들어가는 방식으로  
serviceMessageLoop(), 그리고 마지막으로 LeapC.h의 LeapPollConnection()이 실행되므로써 연결이 시작된다.

```c
LEAP_CONNECTION* OpenConnection(){
...
#if defined(_MSC_VER)
      InitializeCriticalSection(&dataLock);
      pollingThread = (HANDLE)_beginthread(serviceMessageLoop, 0, NULL);
#else
      pthread_create(&pollingThread, NULL, serviceMessageLoop, NULL);
#endif
...
}

static void serviceMessageLoop(void * unused){
...
while(_isRunning){
    unsigned int timeout = 1000;
    result = LeapPollConnection(connectionHandle, timeout, &msg);

    if(result != eLeapRS_Success){
      printf("LeapC PollConnection call was %s.\n", ResultString(result));
      continue;
    }
...
}
```

ConnectionCallbacks 구조체는 Callbacks구조체이다.
Connection을 통해 직접 Callback 함수를 이용하는 예제이다.

```c
In ExampleConnection.h  

/* Callback function pointers */
typedef void (*connection_callback)     ();
typedef void (*device_callback)         (const LEAP_DEVICE_INFO *device);
typedef void (*device_lost_callback)    ();
typedef void (*device_failure_callback) (const eLeapDeviceStatus failure_code,
                                         const LEAP_DEVICE failed_device);
typedef void (*policy_callback)         (const uint32_t current_policies);
typedef void (*tracking_callback)       (const LEAP_TRACKING_EVENT *tracking_event);
typedef void (*log_callback)            (const eLeapLogSeverity severity,
                                         const int64_t timestamp,
                                         const char* message);
typedef void (*config_change_callback)  (const uint32_t requestID, const bool success);
typedef void (*config_response_callback)(const uint32_t requestID, LEAP_VARIANT value);
typedef void (*image_callback)          (const LEAP_IMAGE_EVENT *image_event);
typedef void (*point_mapping_change_callback)(const LEAP_POINT_MAPPING_CHANGE_EVENT *point_mapping_change_event);
typedef void (*head_pose_callback)(const LEAP_HEAD_POSE_EVENT *head_pose_event);

struct Callbacks{
  connection_callback      on_connection;
  connection_callback      on_connection_lost;
  device_callback          on_device_found;
  device_lost_callback     on_device_lost;
  device_failure_callback  on_device_failure;
  policy_callback          on_policy;
  tracking_callback        on_frame;
  log_callback             on_log_message;
  config_change_callback   on_config_change;
  config_response_callback on_config_response;
  image_callback           on_image;
  point_mapping_change_callback on_point_mapping_change;
  head_pose_callback       on_head_pose;
};
extern struct Callbacks ConnectionCallbacks;
```

자주 사용하는 방식이지만 struct에 함수포인터를 넣는 방식이 익숙하지 않아서 정리하면,  
```c
typedef void (*tracking_callback)       (const LEAP_TRACKING_EVENT *tracking_event); 
``` 
이 문장은 인자로 const LEAP_TRACKING_EVENT를 받고 반환형이 void인 tracking_callback 함수포인터를 선언하는 문장이다.  
실제로 위의 tracking_callback 함수포인터로 선언된 on_frame 이라는 변수는 위에 소스에도 나와있지만 
CallbackSample.c에서 다음과 같이 할당되어있다.
```c
ConnectionCallbacks.on_frame               = &OnFrame;
```
그리고 OnFrame함수를 가보면...
```c
static void OnFrame(const LEAP_TRACKING_EVENT *frame){
  printf("Frame %lli with %i hands.\n", (long long int)frame->info.frame_id, frame->nHands);
  for(uint32_t h = 0; h < frame->nHands; h++){
    LEAP_HAND* hand = &frame->pHands[h];
    printf("    Hand id %i is a %s hand with position (%f, %f, %f).\n",
                hand->id,
                (hand->type == eLeapHandType_Left ? "left" : "right"),
                hand->palm.position.x,
                hand->palm.position.y,
                hand->palm.position.z);
  }
}
```
로 적절하게 사용되어있음을 알 수 있다.  
이처럼 다른 인자나 다른 반환형을 필요로 할 경우에는 ExampleConnection.c에서 새로운 Callback함수를 만들어줘야 한다.  

