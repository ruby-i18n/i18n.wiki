Gettext is different than the typical I18n usage as it does not require the creation of aliases (keys) for your translations. 

## Rails 

See [gettext_i18n_rails](https://github.com/grosser/gettext_i18n_rails)

## Standalone 

### Translation Files

Only PO files are required. I18n has its own PO file parser. The filename(s) *must* be named after the locale, e.g., `en.po`, `pt.po`, etc... 

Here's a *very* basic PO file, `pt.po`:
```
# Some optional headers
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"Plural-Forms: nplurals=INTEGER; plural=EXPRESSION;\n"

msgid "bye"
msgstr "tchau"

msgid "bunny rabbit adventure"
msgstr "a aventura da coelhinha" 

msgid "time for bed!"
msgstr "nana nenê!"

```

For more info on the format see the [PO File section of the gettext manual](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html#PO-Files).
Also checkout [Wikipedia's gettext page](https://en.wikipedia.org/wiki/Gettext).

### I18n Code

```ruby
require "i18n"

include I18n::Gettext::Helpers

I18n::Backend::Simple.include(I18n::Backend::Gettext)
I18n.load_path << Dir["*.po"]  # Load all PO file in current directory
I18n.locale = :pt 

puts _("bye") # tchau
puts _("bunny rabbit adventure") # a aventura da coelhinha

# Or 
puts _("bye", :locale => "pt") # tchau

```

For more info see [`I18n::Gettext::Helpers`'s docs](http://www.rubydoc.info/gems/i18n/I18n/Gettext/Helpers).


Using `I18n::Gettext::Helpers` is optional. `I18n.t` will work too, but be cognizant of [this].(https://github.com/svenfuchs/i18n/issues/318).
```ruby
# Setup backends, etc...
puts I18n.t("time for bed!") # nana nenê!
```



