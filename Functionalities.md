# Rendering

1. lhcforms - done, built in
* Should add an option to save the json, instead of displaying
1. jsoneditor - WIP
* Basic conversion done in python
* Need to convert to JS which runs on displaying the page -
** convert the page's json to schema
** pass that schema to the renderer

1. flutter - check with Tilo

# Translation
* Example: AllergyIntolerance questionnaire has some translation
** Labels - done
** AnswerOptions - done
** ValueSets - to do

# Process
Translation works thus:

* check that the resource has a main language
* Check anything that has a translation extension.
For each translation language found,
* Copy the content of that translation extension and the language to a 

```xml
<?xml version='1.0' encoding='utf-8'?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" version="1.2">
  <file original="%FILENAME%" source-language="%SOURCE_LANG%" target-language="%TARGET_LANG%" datatype="x-application/x-tmx+xml">
    <body>

<!-- 
      <trans-unit id="1" resname="welcome">
          <source xml:lang="%SOURCE_LANG%">%UNTRANSLATED_TEXT%</source>
          <target xml:lang="%TARGET_LANG%">%TRANSLATED_TEXT_OR_EMPTY_IF_NOT_YET_THERE%</target>
      </trans-unit>
The following is an example for Belgian French 
-->
      <trans-unit id="1" resname="welcome">
          <source xml:lang="en">Hooray, you're here! The day just got better - enjoy the following tips!</source>
          <target xml:lang="fr-be">Hurrah, tu es là. Ça fait une bonne journée - profite des renseignements suivants !</target>
      </trans-unit>

<!-- 
Optonally, we can - later - define status of translation e.g.
          <target state="needs-translation" xml:lang="%TARGET_LANG%">%TRANSLATED_TEXT_OR_EMPTY_IF_NOT_YET_THERE%</target>
-->



    </body>
  </file>
</xliff>

```






