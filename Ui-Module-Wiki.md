> 간단하게 갤러리에 접근하여 쉽게 사진을 선택하는 BottomSheet 입니다.
# 성능
- 이미지 로드 최적화를하여 렌더링 속도가 빠릅니다.
- 자체 Pagination로 데이터를 효율적으로 불러옵니다.

|전체 화면|앨범 선택|디테일|
|--|--|--|
|![스크린샷 2024-09-13 23 08 05](https://github.com/user-attachments/assets/5edb48ea-ae43-42d7-955d-7d139cb3765b)|![스크린샷 2024-09-13 23 20 58](https://github.com/user-attachments/assets/0067cf6a-41c0-42e9-adbc-550ea639e416)|![스크린샷 2024-09-13 23 21 25](https://github.com/user-attachments/assets/96f93e3f-6fbd-42fb-a582-7c6ca68bdaa1)|

# Developer Guide
PhotoPickerBottomSheet.kt
## example
```kotlin
PhotoPickerBottomSheet()
    .setCameraUri(getCameraUri())
    .setMaxCount(5)
    .setSubmitListener {
        // submit callback
    }
    .setCancelListener {
        // cancel callback
    }
    .setMaxSelectedListener {
        // max selected callback
    }
    .simpleShow(childFragmentManager)
```
```kotlin
private fun getCameraUri(): Uri {
    val imageName = "temp_image.jpg"
    return FileProvider.getUriForFile(
        requireContext(),
        "${requireContext().packageName}.provider",
        File(requireContext().cacheDir, imageName)
    )
}
```

- 많은 애용바랍니다. :)