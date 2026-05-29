======
Poland
======

.. _localizations/poland/modules:

Modules
=======

The following modules are installed automatically with the Polish localization:

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Name
     - Technical name
     - Description
   * - :guilabel:`Poland - Accounting`
     - `l10n_pl`
     - Polish :ref:`fiscal localization package <fiscal_localizations/packages>`, complete with the
       local chart of accounts, taxes, tax report, and fiscal positions.
   * - :guilabel:`Poland - Accounting Reports`
     - `l10n_pl_reports`
     - Accounting reports for Poland.
   * - :guilebel:`Polish - E-Invoicing FA (3)`
     - `l10n_pl_edi`
     - Support for electronic invoices in Poland via KSeF.
   * - :guilabel:`Poland - Taxable Supply Date`
     - `l10n_pl_taxable_supply_date`
     - Support of taxable supply date.
   * - :guilabel:`Poland - Accounting - Bank Account Verification`
     - `l10n_pl_bank_verification`
     - Verification of the VAT/Bank account number combination for PL to PL payments over 15.000
       PLN.
   * - :guilabel:`Poland - JPK FA Reports`
     - `l10n_pl_reports_jpk_fa`
     - Possibility to generate JPK_FA XML reports for Poland
   * - :guilabel:`Poland - JPK_VAT PoS Enterprise`
     - `l10n_pl_reports_pos_jpk`
     - Integration of PoS information for the JPK report for Poland
   * :guilabel:`Poland - SAFT Income Tax Report (JPK KR PD)`
     - l10n_pl_reports_account_saft`
     - Possibility to generate the JPK_KR_PD XML report for poland

.. note::
   The module automatically installs core configurations. A manual :doc:`update
   </applications/general/apps_modules>` may be required for missing elements or updates.

.. _localizations/poland/loc-review:

Localization overview
=====================

KSeF integration
================

KSeF is Poland's mandatory, centralized electronic invoicing system to issue, transmit, and store
electronic invoices according to Polish regulations.

Configuration
-------------

The Polish Ministry of Finance provides `documentation <https://www.youtube.com/watch?v=V6E1fGUFPw4&list=PLGj5OAFBHLKX0cEVGjcGplnbX6LpDFF38&index=1>`_
on how the KSeF platforms works. For an Odoo configuration, only the **certificate** and **private
key** are required.

Link to sign in/up https://ap.ksef.mf.gov.pl/web/

test and pre-production links https://ksef.podatki.gov.pl/aplikacja-podatnika-ksef-20/ (at the bottom)

#. Once acquired, open the **Accounting** app and navigate to :menuselection:`Configuration -->
   Settings`.
#. Then, scroll down to the :guilabel:`Polish Localization`, and enable :guilabel:`Allow KSeF
   integration`.
#. Enter a name for your certificate in the recently enabled field, then click :guilabel:`Create and
   edit...`.
#. In the pop-up window, click :guilabel:`Upload your file`, select the **certificate** you acquired
   from the KSeF platform to upload it. In the :guilabel:`Certificate Password`, input the password
   you created during the application for a certificate.
#. Once the certificate is uploaded, the :guilabel:`Private Key` field will appear. Input the
   private key acquired from KSeF by clicking the (empty) field and selecting :guilabel:`Create`
   from the drop-down menu. Finally, click :guilabel:`Save`.

You are now able to send invoices to the KSeF portal.
