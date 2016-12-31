This doc is a WIP, and contains only raw information that I took note of while doing i18n.

Files to translate are either given by the gem (eg: momentjs), or in the `config/locales` directory.
Some files there may be available at the application's repo (eg: kaminari, rails, etc.).
Everything specific to the website is in `en.yml`, which is the file needing an actual translation.

To activate a locale:
- Add the locale to the enabled locales (in `controllers/application_controller.rb` once we've fixed #595)
- Activate the `moment` locale in the `assets/javascripts/application.js` (see the 'fr' example)

You can check missing translations by running `i18n-tasks missing` in the `WcaOnRails` directory.
5 translations are expected to be missing (those under 'datepicker' or 'timepicker') for every language but english.

## Dealing with special keys

### Using variables

### Using html

todo

### Dealing with pluralization

todo


## The Internationalizer

### Getting started

todo: a small walkthrough


### Synchronizing/Updating a remote locale

todo: describe why it's good and how to use it


