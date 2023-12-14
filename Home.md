Welcome to the IOD-L07-Beta wiki!

```
    static public String deleteDuplicates(String text){
        String[] words = text.split(" ");
        var result = new StringBuilder();

        int i = 0;
        while (i < words.length) {
            result.append(words[i]).append(" ");
            while (i < words.length - 1 && words[i].equals(words[i + 1])) {
                i++;
            }
            i++;
        }
        return result.toString();
   }
```