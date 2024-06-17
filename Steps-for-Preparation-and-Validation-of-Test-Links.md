### Steps for Preparation and Validation of Test Links

#### Overview:
This task involves preparing and validating test URLs by combining various components such as merchant IDs, URLs, append URLs, link names, and URL parameter orders. This process ensures the URLs are correctly formatted and functional for tracking purposes.

#### Steps for Preparation of Test Links:

1. **Collect Necessary Components:**
    - Merchant ID (mid)
    - Merchant URL (merchants url)
    - Merchant Append URL (merchants append_url)

2. **Define Link Name:**
    - Construct the link name using the merchant ID:
      ```ruby
      link_name = "t#{mid}testlink"
      ```

3. **Fetch URL Parameter Order:**
    - Obtain the URL parameter order from the appropriate source (e.g., aggregator or merchant table):
      ```ruby
      url_param_order = "[goto][urlpart]?[param]=[linkid][append_url]"
      ```

4. **Gather URL Parts:**
    - **Goto URL:** From the aggregator table.
    - **URL Part:** From the merchant table.
    - **Tracking Parameter:** From the aggregator table.
    - **Link ID:** Prepared in the Perl code.

5. **Combine URL Components:**
    - Use the URL parameter order to construct the final test URL:
      ```ruby
      final_url = "#{goto_url}#{url}?#{tracking_parameter}=#{link_id}#{append_url}"
      ```

#### Detailed Steps with Example Data:

1. **Collect Data:**
    - **Merchant ID (mid):** `26608`
    - **Merchant URL (url):** `t/14678/63467`
    - **Merchant Append URL (append_url):** `nil`
    - **Link Name:** Constructed as `t26608testlink`
    - **URL Parameter Order:** `[goto][urlpart]?[param]=[linkid][append_url]`

2. **Data from Debug Session:**
    - **Parameters:**
      ```ruby
      params = {"mid"=>"26608", "rid"=>"15", "controller"=>"merchant", "action"=>"mrch_req_info"}
      ```
    - **Link Name Construction:**
      ```ruby
      link_name = "t26608testlink"
      ```

3. **URL Parts from Tables:**
    - **Goto URL:** `https://track.commissionfactory.com.au/`
    - **URL Part:** `t/14678/63467`
    - **Tracking Parameter:** `UniqueId`
    - **Link ID:** `s9999999s` (prepared in Perl code)

4. **Combine Components:**
    - Construct the final URL using the formula and gathered components:
      ```ruby
      final_url = "https://track.commissionfactory.com.au/t/14678/63467?UniqueId=s9999999s"
      ```

#### Steps for Validation of Test Links:

This task involves creating and implementing URL validation rules for different URL formats. The goal is to ensure URLs conform to specific patterns, which helps in maintaining data integrity and security. Below are the steps taken for the task and a future approach plan for the team.

#### Steps Taken for Validating URLs:

1. **Understand URL Patterns:**
    - Identify the URL formats that need validation.
    - Gather examples of URLs that should pass and fail validation.

2. **Write Regular Expressions (Regex) for Validation:**
    - Write individual regex patterns for each URL format.
    - Test each regex pattern to ensure it correctly identifies valid and invalid URLs.

3. **Combine Multiple Regex Patterns:**
    - If multiple URL formats need to be validated together, combine the regex patterns using the alternation operator `|`.
    - Ensure the combined regex pattern is accurate and efficient.

4. **Handle Edge Cases:**
    - Identify potential edge cases where the URL might not conform exactly to the expected patterns.
    - Adjust the regex to handle these edge cases.

5. **Implement Validation in Code:**
    - Use the regex patterns in the code to validate URLs.
    - Ensure the validation logic is placed at the appropriate location in the codebase (e.g., form submission, API endpoint).

6. **Test Validation Rules:**
    - Create test cases for each URL format, including edge cases.
    - Validate URLs using the test cases to ensure the regex patterns work correctly.

7. **Review and Optimize:**
    - Review the regex patterns for any possible optimizations.
    - Refactor the code if necessary to improve readability and performance.

#### Example Validation Rule Setup:

1. **Validation Rule Setup:**
    - Ensure the final URL matches the expected pattern using a regular expression.
    - Example Regex Validation:
      ```perl
      unless ($url =~ m{^https?://(?:www\.)?(?:domain1\.com|domain2\.net)/.*[?&](?:param1=\d+_\d+_\d+|param2=\d+&param3=\d+&param4=\d+|param3=\d+&param4=\d+|param4=\d+&param3=\d+)&r=%2F}i) {
          $pr->{error} .= "Invalid URL";
      }
      ```

2. **Test Cases:**
    - Create various test cases to ensure the URL matches the expected format.
    - **Valid URL Example:**
      ```ruby
      valid_url = "https://track.commissionfactory.com.au/t/14678/63467?UniqueId=s9999999s"
      ```
    - **Invalid URL Example:**
      ```ruby
      invalid_url = "https://invalid.com/12345"
      ```

#### Combined Validation Rule Example:

For the given URLs:
- `https://www.bellatio-kerstversiering.nl/?tt=31217_12_191286_&r=%2F`
- `https://tc.tradetracker.net/?c=30231&m=12&a=191286&r=&u=`
- `https://www.decoaction.nl/tradetracker-redirect?tt=1806_12_191286_&r=%2F`

**Combined Validation Rule:**
```perl
unless ($url =~ m{^https?://(?:www\.)?(?:bellatio-kerstversiering\.nl|tc\.tradetracker\.net|www\.decoaction\.nl)/.*[?&](?:tt=\d+_\d+_\d+|c=\d+&m=\d+&a=\d+|m=\d+&a=\d+|a=\d+&m=\d+)&r=%2F}i) {
    $pr->{error} .= "Invalid URL";
}
```

**Example Regex and Validation Rule:**
```perl
my $url = "https://www.bellatio-kerstversiering.nl/?tt=31217_12_191286_&r=%2F";
unless ($url =~ m{^https?://(?:www\.)?(?:bellatio-kerstversiering\.nl|tc\.tradetracker\.net|www\.decoaction\.nl)/.*[?&](?:tt=\d+_\d+_\d+|c=\d+&m=\d+&a=\d+|m=\d+&a=\d+|a=\d+&m=\d+)&r=%2F}i) {
    $pr->{error} .= "Invalid URL";
}
```

Refer to recent changes in the Perl side code:
- [JIRA Task GCEINBAU-1995](https://jira.tenerity.com/browse/GCEINBAU-1995)
- [Bitbucket Commit 42a6dbf9](https://bitbucket.org/trilegiant-production/inn-toprebate/commits/42a6dbf9fabd37949fcbc7e397b30a2ebbf2955a)