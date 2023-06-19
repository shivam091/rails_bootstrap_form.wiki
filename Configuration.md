## Configuration

`rails_bootstrap_form` can be used without any configuration. However, `rails_bootstrap_form` does have an optional configuration file at `config/initializers/rails_bootstrap_form.rb` for setting options that affect all generated forms in an application. This configuration file is created using the generator 
 by running the command: 
  
 ``` 
 $ rails generate rails_bootstrap_form:install 
 ``` 
  
 Example: 
  
 ```ruby 
 # config/initializers/rails_bootstrap_form.rb 
 RailsBootstrapForm.configure do |config| 
   # to make forms non-compliant with W3C. 
   config.default_form_attributes = {novalidate: true} 
 end 
 ``` 
  
 The current configuration options are: 
  
 | Option | Default value | Description | 
 |---------------------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
 | `default_form_attributes` | | Set this option to `{novalidate: true}` to instruct `rails_bootstrap_form` to skip all HTML 5 validation. | 
 
## Test