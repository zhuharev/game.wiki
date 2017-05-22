## Загрузка изображения пользователя

Для загрузки аватара пользователя, нужно послать картинку по адресу `/user/avatar`. Тело запрос должно быть формата Multipart, а файл должен находиться в поле `file`.

Пример кода загрузки:

```java
public static Boolean uploadFile(String serverURL, File file) {
    try {

        RequestBody requestBody = new MultipartBuilder()
                .type(MultipartBuilder.FORM)
                .addFormDataPart("file", file.getName(),
                    RequestBody.create(MediaType.parse("iamge/jpeg"), file))
                .build();

        Request request = new Request.Builder()
                .url(serverURL)
                .post(requestBody)
                .build();

        client.newCall(request).enqueue(new Callback() {

            @Override
            public void onFailure(Request request, IOException e) {
                // Handle the error
            }

            @Override
            public void onResponse(Response response) throws IOException {
                if (!response.isSuccessful()) {
                    // Handle the error
                }
                // Upload successful
            }
        });

        return true;
    } catch (Exception ex) {
        // Handle the error
    }
    return false;
}
```

Адрес изображения появится в поле `avatar_url` юзера.