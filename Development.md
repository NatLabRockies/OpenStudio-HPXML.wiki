To add a new technology to the OpenStudio-HPXML measure:
1. **HPXML inputs**: Update EPValidator.rb to specify HPXML required inputs for the technology.
2. **HPXML class**: Update hpxml.rb get_foo() and add_foo() methods to include any new HPXML inputs, etc.
3. **OpenStudio model**: Update measure.rb (or appropriate resource file) to add the technology to the OpenStudio model.
4. **Testing**: Update Rakefile to add new HPXML test file(s) with technology. Run `rake update_measures` to regenerate HPXML test files (and apply rubocop formatting). Update tests\hpxml_translator_test.rb if needed to create additional tests. Run `openstudio tests\hpxml_translator_test.rb` to run all tests (or git push and let the CI run).
8. **Finalize**: Issue a Pull Request, get review, and merge.