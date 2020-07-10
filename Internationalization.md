Internationalization is the process of making your app able to adapt to different languages, regions, and cultures. Because a single language can be used in multiple parts of the world, your app should adapt to the regional and cultural conventions of where a person resides. An internationalized app appears as if it is a native app in all the languages and regions it supports.

## Angular NGX-Translate
We are using ngx-translate in internationalizing our application.

First, we need to declare the Translate Module in the root NgModule of the application.
```
app.module.ts
 TranslateModule.forRoot({
  loader: {
   provide: TranslateLoader,
   useFactory: HttpLoaderFactory,
   deps: [HttpBackend],
  },
 }),
```
Next, we need to declare the translate module at our SharedModule
```
@NgModule({
    exports: [
        TranslateModule
    ]
})
export class SharedModule { }
```
## Declaring Languages
Language translations should be placed under the i18n folder within the assets folder. Each language is stored in a separate json file.

## Declaring words/phrases to be translated into different languages
```
de.json
{
  "Common": {
     "Save" : "Zurück"
   }
}
```
```
en.json
{
  "Common": {
     "Save" : "Save"
   }
}
```
Based from the examples above, whatever words, phrases or sentences you want to translate, ensure that it is also defined in all of your other JSON language files. This is to ensure that whatever language you choose, there will always be an equivalent translation.

## Using translate pipe

