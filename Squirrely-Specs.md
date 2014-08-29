Just a place to store specs that fail intermittently. Consider these low-priority Chores.

Digest::Digest is deprecated; use Digest
Thin web server (v1.6.2 codename Doc Brown)
Maximum connections set to 1024
Listening on 0.0.0.0:31337, CTRL+C to stop
.......................................
  1) Assigns Editor Admin can assign an editor to a paper
     Failure/Error: paper_page = dashboard_page.view_submitted_paper paper
       expected #has_css?("#paper-title") to return true, got false
     # ./spec/support/pages/edit_paper_page.rb:22:in `initialize'
     # ./spec/support/pages/dashboard_page.rb:33:in `new'
     # ./spec/support/pages/dashboard_page.rb:33:in `view_submitted_paper'
     # ./engines/standard_tasks/spec/features/assign_editor_task_spec.rb:21:in `block (2 levels) in <top (required)>'
...........Digest::Digest is deprecated; use Digest
.....................................Digest::Digest is deprecated; use Digest
.Digest::Digest is deprecated; use Digest
....................2014-08-28T22:11:29Z 2841 TID-ospkti7g8 INFO: Sidekiq client with redis options {}
........................................................................................................................................................................................................
  2) Upload default CSS on journal admin page uploading an ePub CSS source
     Failure/Error: expect(journal_page.epub_css_saved?).to eq(true)
     Capybara::ElementNotFound:
       Unable to find css ".epub-css.save-status"
     # ./spec/support/pages/journal_page.rb:71:in `epub_css_saved?'
     # ./spec/features/journal_admin_upload_css_spec.rb:19:in `block (2 levels) in <top (required)>'
.................................................................................................................................................................................Digest::Digest is deprecated; use Digest
...................................................................................................................................

Failures:

  1) Assigns Editor Admin can assign an editor to a paper
     Failure/Error: paper_page = dashboard_page.view_submitted_paper paper
       expected #has_css?("#paper-title") to return true, got false
     # ./spec/support/pages/edit_paper_page.rb:22:in `initialize'
     # ./spec/support/pages/dashboard_page.rb:33:in `new'
     # ./spec/support/pages/dashboard_page.rb:33:in `view_submitted_paper'
     # ./engines/standard_tasks/spec/features/assign_editor_task_spec.rb:21:in `block (2 levels) in <top (required)>'

  2) Upload default CSS on journal admin page uploading an ePub CSS source
     Failure/Error: expect(journal_page.epub_css_saved?).to eq(true)
     Capybara::ElementNotFound:
       Unable to find css ".epub-css.save-status"
     # ./spec/support/pages/journal_page.rb:71:in `epub_css_saved?'
     # ./spec/features/journal_admin_upload_css_spec.rb:19:in `block (2 levels) in <top (required)>'

Finished in 10 minutes 24 seconds (files took 4.06 seconds to load)