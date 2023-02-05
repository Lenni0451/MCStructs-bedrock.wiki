## Components
The following text components are implemented:
 - RootBedrockComponent
 - StringBedrockComponent
 - TranslationBedrockComponent
 - ScoreBedrockComponent
 - SelectorBedrockComponent

## RootBedrockComponent
The root bedrock component is the always required base component for all bedrock components.\
The bedrock edition does not support siblings like the java edition does.

The root component only contains a list of children components.

## Translations
Translations in the bedrock edition are done using the ``TranslationBedrockComponent`` or directly in the chat packet.\
Translation keys have a special format which allows prepending and appending to the translation key.\
Check out the javadoc in the ``BedrockTranslator`` class for more information.

## Formatting
The bedrock edition also has no concept of component based formatting like the java edition does.\
All colors and formattings are done by using the ``§`` character in the string.

The set formatting carry over to the following components until they are changed again.

## Serializing/Deserializing Texts
The serializer and deserializer are implemented in the ``BedrockComponentSerializer`` class.\
It contains all methods required.

### Serializing
To serialize a bedrock component you can use the following methods:
 - serialize(textComponent)
 - serializeJson(textComponent)

### Deserializing
 - deserialize(string)
 - deserialize(jsonElement)
 - deserializeReader(string)
 - deserializeLenientReader(string)
 - deserializeReader(string, lenient)

All methods can throw a ``JsonParseException`` if the json is not a valid bedrock component.\
The only component which can be deserialized is the ``RootBedrockComponent``.