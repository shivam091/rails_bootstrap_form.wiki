## Installation 

Install Bootstrap 5. There are many ways to do this, depending on the asset pipeline you're using in your Rails application. 
 One way is to use the gem that works with Sprockets. To do so, in a brand new Rails 7.0 application created _without_ the 
 `--webpacker` option, add the `bootstrap` gem to your `Gemfile`: 
  
 ```ruby 
 gem "bootstrap", "~> 5.0" 
 ``` 
  
 And follow the remaining instructions in the [official bootstrap installation guide](https://github.com/twbs/bootstrap-rubygem#a-ruby-on-rails) 
 for setting up `application.scss` and `application.js`. 
  
 Add the `rails_bootstrap_form` gem to your `Gemfile`: 
  
 ```ruby 
 gem "rails_bootstrap_form", "~> 0.9.4" 
 ``` 
  
 Then: 
  
 `bundle install` 
  
 Depending on which CSS pre-processor you are using, adding the bootstrap form styles differs slightly. 
 If you use Rails in the default mode without any pre-processor, you'll have to add the following line to your `application.css` file: 
  
 ```css 
 *= require rails_bootstrap_form 
 ``` 
  
 If you followed the [official bootstrap installation guide](https://github.com/twbs/bootstrap-rubygem#a-ruby-on-rails), 
 you'll probably have switched to SCSS. In this case add the following line to your `application.scss`: 
  
 ```scss 
 @import "rails_bootstrap_form"; 
 ``` 
 