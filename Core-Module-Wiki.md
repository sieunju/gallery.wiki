# Core Module
> Util related modules required to use the Gallery.

## Developer Guide
- DI Hilt Library Used
```kotlin
com.gallery.core.Factory.kt
class Factory {
    companion object {

        /**
         * Do not Activity Context!
         * @param context Application Context
         */
        fun create(context: Context): GalleryProvider {
            return GalleryProviderImpl(context)
        }
    }
}     
Hilt.kt
@Singleton
@Provides
fun provideGalleryCore(
@ApplicationContext context: Context
): GalleryProvider = Factory.create(context)
```

## public methods

### fetchDirectories()
> Find information about the album in the gallery.

- Return Type
    - List GalleryFilterData
- Return Data Model
    ```kotlin
    data class GalleryFilterData(
    val bucketId: String, // Album Id
    val bucketName: String, // Album Name
    val photoUri: String, // Album First Image Thumb
    val count: Int // Album Total Count
    )
    ```
---
### fetchGallery(params: GalleryQueryParameter)
> Find information about the album you want to view in the gallery.
- Parameter Data Model
```kotlin
class GalleryQueryParameter {
    var filterId: String = "" // Album id
    var isAscOrder: Boolean = false // is Ascending order
}
```
- Return Type
    - Cursor

---

### fetchGallery()
> Search for all the pictures in the gallery.
- Return Type
    - Cursor
---   

### cursorToPhotoUri(cursor: Cursor)
> Converter Current Cursor -> Images Local Uri content://

- Return Type
    - String (Nullable)
- Return Example
    - content://....

---

### pathToBitmap(path: String)
> Converter Local Path -> Bitmap
- Return Type
    - Bitmap
- Return Exception
    - IOException, IllegalArgumentException, FileNotFoundException

---
### pathToBitmap(path: String, limitWidth: Int)
> Converter Local Path -> Resize Bitmap (Limit Width Type)

- Return Type
    - Bitmap
- Return Exception
    - IOException, IllegalArgumentException, FileNotFoundException

---
### pathToBitmap(@DrawableRes resId: Int)
> Converter Local Drawable Resource Id -> Bitmap

- Return Type
    - Bitmap
- Return Exception
    - IOException, IllegalArgumentException, FileNotFoundException

---
### bitmapToMultipart(bitmap: Bitmap, name: String)
> Converter Bitmap -> okhttp3.MultipartBody.Part.  
File Format .jpg

- Parameter 'name'
    - MultipartBody key Name
- Return Type
    - okhttp3.MultipartBody.part

---

### bitmapToMultipart(bitmap: Bitmap, name: String, fileName: String, suffix: String)
> Converter Bitmap -> okhttp3.MultipartBody.Part.  
Custom FileName, Custom File Format Overriding Func Type

- Parameter 
    - 'name' -> MultipartBody key Name
    - 'fileName' -> MultipartBody File Name
    - 'suffix' -> .jpg, .png
- Return Type
    - okhttp3.MultipartBody.part

---

