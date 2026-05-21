=====
Adyen
=====

Connecting an Adyen payment terminal to **Odoo Point of Sale** allows you to offer customers a
smooth payment experience while simplifying the work of cashiers.

.. important::
   - Adyen payment terminals do not require an :doc:`IoT Box </applications/general/iot>`.
   - Adyen terminals can be used in many countries, but not worldwide. Check the `List of countries
     supported by Adyen <https://docs.adyen.com/point-of-sale/what-we-support/supported-languages/>`_.

.. seealso::
   - :doc:`Online payments with Adyen </applications/finance/payment_providers/adyen>`
   - `List of payment methods supported by Adyen <https://docs.adyen.com/point-of-sale/what-we-support/payment-methods/>`_
   - `List of Adyen terminals <https://docs.adyen.com/point-of-sale/what-we-support/select-your-terminals/>`_

.. _adyen/configuration:

Adyen configuration
===================

Start by creating an `Adyen account <https://docs.adyen.com/get-started-with-adyen>`_ and ordering
a terminal through the `Adyen Customer Area
<https://authn-live.adyen.com/authn/ui/login?request=eyJBdXRoblJlcXVlc3QiOnsiYWN0aXZpdHlHcm91cCI6IkJPX0NBIiwiY3JlZHNSZWFzb24iOlsiTG9nZ2luZyBpbiB0byBhcHBsaWNhdGlvbiBjYSJdLCJmb3JjZU5ld1Nlc3Npb24iOiJmYWxzZSIsImZvcmdvdFBhc3N3b3JkVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvbG9iYnlcL3Bhc3N3b3JkLXJlc2V0XC9mb3Jnb3QtcGFzc3dvcmQiLCJyZXF1ZXN0VGltZSI6IjIwMjYtMDUtMjJUMTM6MTQ6MzgrMDI6MDAiLCJyZXF1ZXN0ZWRDcmVkZW50aWFscyI6W3siUmVxdWVzdGVkQ3JlZGVudGlhbCI6eyJhY2NlcHRlZEFjdGl2aXR5IjpbeyJBY2NlcHRlZEFjdGl2aXR5Ijp7ImFjdGl2aXR5R3JvdXAiOiJCT19DQSIsImFjdGl2aXR5VHlwZSI6IklNUExJQ0lUIiwibWlsbGlzZWNvbmRzQWdvIjo5MDAwMDB9fV0sInR5cGUiOiJQQVNTV09SRCJ9fSx7IlJlcXVlc3RlZENyZWRlbnRpYWwiOnsiYWNjZXB0ZWRBY3Rpdml0eSI6W3siQWNjZXB0ZWRBY3Rpdml0eSI6eyJhY3Rpdml0eUdyb3VwIjoiQk9fQ0EiLCJhY3Rpdml0eVR5cGUiOiJHUkFDRV9DT09LSUUiLCJtaWxsaXNlY29uZHNBZ28iOjB9fV0sInR5cGUiOiJUV09fRkFDVE9SIn19XSwicmVxdWVzdGluZ0FwcCI6ImNhIiwicmV0dXJuVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvY2FcLyIsInNpZ25hdHVyZSI6IlYwMDRTeEtQRlMyNzZMWDV5N01aSGx3SHhHMFRSZHc2aG9GUHZvUHhjOXpSSktQTT0ifX0%3D>`_.
Once you receive the terminal, set up the physical device by following the instructions displayed on
the terminal screen.

To connect the Adyen terminal to Odoo, you need to:

- :ref:`adyen/api`.
- :ref:`adyen/identifier`.
- :ref:`adyen/merchant-account`.
- :ref:`adyen/event-urls`.

.. tip::
   Log in to your **Test account** to try the integration without charging customers.
   Switch to your **Live account** once you are ready to accept payments.

.. seealso::
   - `Adyen Docs - Payment terminal quickstart guides <https://docs.adyen.com/point-of-sale/user-manuals>`_
   - `Odoo Point of Sale: Adyen tutorial <https://www.youtube.com/watch?v=g5h3rcVjlpw>`_

.. _adyen/api:

Generate an Adyen API key
-------------------------

The Adyen API key is used to authenticate requests from the Adyen terminal. To generate an API key:

#. Go to your `Adyen Customer Area
   <https://authn-live.adyen.com/authn/ui/login?request=eyJBdXRoblJlcXVlc3QiOnsiYWN0aXZpdHlHcm91cCI6IkJPX0NBIiwiY3JlZHNSZWFzb24iOlsiTG9nZ2luZyBpbiB0byBhcHBsaWNhdGlvbiBjYSJdLCJmb3JjZU5ld1Nlc3Npb24iOiJmYWxzZSIsImZvcmdvdFBhc3N3b3JkVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvbG9iYnlcL3Bhc3N3b3JkLXJlc2V0XC9mb3Jnb3QtcGFzc3dvcmQiLCJyZXF1ZXN0VGltZSI6IjIwMjYtMDUtMjJUMTM6MTQ6MzgrMDI6MDAiLCJyZXF1ZXN0ZWRDcmVkZW50aWFscyI6W3siUmVxdWVzdGVkQ3JlZGVudGlhbCI6eyJhY2NlcHRlZEFjdGl2aXR5IjpbeyJBY2NlcHRlZEFjdGl2aXR5Ijp7ImFjdGl2aXR5R3JvdXAiOiJCT19DQSIsImFjdGl2aXR5VHlwZSI6IklNUExJQ0lUIiwibWlsbGlzZWNvbmRzQWdvIjo5MDAwMDB9fV0sInR5cGUiOiJQQVNTV09SRCJ9fSx7IlJlcXVlc3RlZENyZWRlbnRpYWwiOnsiYWNjZXB0ZWRBY3Rpdml0eSI6W3siQWNjZXB0ZWRBY3Rpdml0eSI6eyJhY3Rpdml0eUdyb3VwIjoiQk9fQ0EiLCJhY3Rpdml0eVR5cGUiOiJHUkFDRV9DT09LSUUiLCJtaWxsaXNlY29uZHNBZ28iOjB9fV0sInR5cGUiOiJUV09fRkFDVE9SIn19XSwicmVxdWVzdGluZ0FwcCI6ImNhIiwicmV0dXJuVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvY2FcLyIsInNpZ25hdHVyZSI6IlYwMDRTeEtQRlMyNzZMWDV5N01aSGx3SHhHMFRSZHc2aG9GUHZvUHhjOXpSSktQTT0ifX0%3D>`_.
#. Navigate to :menuselection:`Developers --> API credentials` in the left menu.
#. Select existing credentials or create new ones:

   #. Click :icon:`fa-plus-circle` :guilabel:`Create new credential`.
   #. In the :guilabel:`Create API credential` pop-up window, select :guilabel:`Web service user` as
      :guilabel:`Credential type`.
   #. Optionally, enter a :guilabel:`Description`.
   #. Click :guilabel:`Create credential`.

#. In the :guilabel:`Server settings` section of the :guilabel:`Configure API credential` page,
   click :guilabel:`Generate API key` next to the :guilabel:`API key` field.
#. Click the :icon:`fa-copy` (:guilabel:`Copy API key`) icon and save the value for the
   :ref:`adyen/method-creation` step.
#. Click :guilabel:`Save changes`.

.. seealso::
   - `Adyen Docs - API credentials
     <https://docs.adyen.com/development-resources/api-credentials#generate-api-key>`_.

.. _adyen/identifier:

Locate the Adyen terminal identifier
------------------------------------

The Adyen terminal identifier, also known as **POIID**, is the terminal's unique string used to
identify the physical payment terminal.

To locate this identifier:

#. Go to your `Adyen Customer Area
   <https://authn-live.adyen.com/authn/ui/login?request=eyJBdXRoblJlcXVlc3QiOnsiYWN0aXZpdHlHcm91cCI6IkJPX0NBIiwiY3JlZHNSZWFzb24iOlsiTG9nZ2luZyBpbiB0byBhcHBsaWNhdGlvbiBjYSJdLCJmb3JjZU5ld1Nlc3Npb24iOiJmYWxzZSIsImZvcmdvdFBhc3N3b3JkVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvbG9iYnlcL3Bhc3N3b3JkLXJlc2V0XC9mb3Jnb3QtcGFzc3dvcmQiLCJyZXF1ZXN0VGltZSI6IjIwMjYtMDUtMjJUMTM6MTQ6MzgrMDI6MDAiLCJyZXF1ZXN0ZWRDcmVkZW50aWFscyI6W3siUmVxdWVzdGVkQ3JlZGVudGlhbCI6eyJhY2NlcHRlZEFjdGl2aXR5IjpbeyJBY2NlcHRlZEFjdGl2aXR5Ijp7ImFjdGl2aXR5R3JvdXAiOiJCT19DQSIsImFjdGl2aXR5VHlwZSI6IklNUExJQ0lUIiwibWlsbGlzZWNvbmRzQWdvIjo5MDAwMDB9fV0sInR5cGUiOiJQQVNTV09SRCJ9fSx7IlJlcXVlc3RlZENyZWRlbnRpYWwiOnsiYWNjZXB0ZWRBY3Rpdml0eSI6W3siQWNjZXB0ZWRBY3Rpdml0eSI6eyJhY3Rpdml0eUdyb3VwIjoiQk9fQ0EiLCJhY3Rpdml0eVR5cGUiOiJHUkFDRV9DT09LSUUiLCJtaWxsaXNlY29uZHNBZ28iOjB9fV0sInR5cGUiOiJUV09fRkFDVE9SIn19XSwicmVxdWVzdGluZ0FwcCI6ImNhIiwicmV0dXJuVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvY2FcLyIsInNpZ25hdHVyZSI6IlYwMDRTeEtQRlMyNzZMWDV5N01aSGx3SHhHMFRSZHc2aG9GUHZvUHhjOXpSSktQTT0ifX0%3D>`_.
#. Navigate to :menuselection:`In-person payments --> Payment devices` to view a list of all your
   devices.

   .. tip::
      Active devices are marked with a :icon:`os-green-dot` green dot.

#. Select the terminal you want to connect.

   .. tip::
      If you have multiple devices, identify your terminal using the serial number printed on
      the back of the device.

#. On the :guilabel:`Settings` page, click the terminal identifier's label to copy it to the
   clipboard and save the value for the :ref:`adyen/method-creation` step.

   .. image:: adyen/copy-terminal-identifier.png
      :alt: Clicking the identifier's name to copy it to clipboard.

.. admonition:: :icon:`fa-info` Info

   The terminal identifier combines the device model and serial number, e.g.,
   `S1F2L-000158215112256`.

.. _adyen/merchant-account:

Locate the Merchant account
---------------------------

To locate the merchant account's name:

#. Navigate to the :ref:`terminal's settings <adyen/identifier>`.
#. Click the :guilabel:`Merchant` name.
#. Click the merchant account name to copy it to the clipboard and save the value for the
   :ref:`adyen/method-creation` step.

   .. image:: adyen/adyen-merchant-account.png
      :alt: Clicking the merchant account's name to copy it to clipboard.

.. _adyen/event-urls:

Set the Event URLs
------------------

To allow Odoo to receive payment notifications, you must configure the terminal :guilabel:`Event
URLs`. To do so,

#. Go to your `Adyen Customer Area
   <https://authn-live.adyen.com/authn/ui/login?request=eyJBdXRoblJlcXVlc3QiOnsiYWN0aXZpdHlHcm91cCI6IkJPX0NBIiwiY3JlZHNSZWFzb24iOlsiTG9nZ2luZyBpbiB0byBhcHBsaWNhdGlvbiBjYSJdLCJmb3JjZU5ld1Nlc3Npb24iOiJmYWxzZSIsImZvcmdvdFBhc3N3b3JkVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvbG9iYnlcL3Bhc3N3b3JkLXJlc2V0XC9mb3Jnb3QtcGFzc3dvcmQiLCJyZXF1ZXN0VGltZSI6IjIwMjYtMDUtMjJUMTM6MTQ6MzgrMDI6MDAiLCJyZXF1ZXN0ZWRDcmVkZW50aWFscyI6W3siUmVxdWVzdGVkQ3JlZGVudGlhbCI6eyJhY2NlcHRlZEFjdGl2aXR5IjpbeyJBY2NlcHRlZEFjdGl2aXR5Ijp7ImFjdGl2aXR5R3JvdXAiOiJCT19DQSIsImFjdGl2aXR5VHlwZSI6IklNUExJQ0lUIiwibWlsbGlzZWNvbmRzQWdvIjo5MDAwMDB9fV0sInR5cGUiOiJQQVNTV09SRCJ9fSx7IlJlcXVlc3RlZENyZWRlbnRpYWwiOnsiYWNjZXB0ZWRBY3Rpdml0eSI6W3siQWNjZXB0ZWRBY3Rpdml0eSI6eyJhY3Rpdml0eUdyb3VwIjoiQk9fQ0EiLCJhY3Rpdml0eVR5cGUiOiJHUkFDRV9DT09LSUUiLCJtaWxsaXNlY29uZHNBZ28iOjB9fV0sInR5cGUiOiJUV09fRkFDVE9SIn19XSwicmVxdWVzdGluZ0FwcCI6ImNhIiwicmV0dXJuVXJsIjoiaHR0cHM6XC9cL2NhLWxpdmUuYWR5ZW4uY29tXC9jYVwvY2FcLyIsInNpZ25hdHVyZSI6IlYwMDRTeEtQRlMyNzZMWDV5N01aSGx3SHhHMFRSZHc2aG9GUHZvUHhjOXpSSktQTT0ifX0%3D>`_.
#. Navigate to the :ref:`terminal's settings <adyen/identifier>`.
#. Select :guilabel:`Integrations` from the left menu.

   .. important::
      Ensure you are configuring the :guilabel:`Terminal level terminal settings`, *not* the
      :guilabel:`Merchant level terminal settings`.

      .. image:: adyen/adyen-settings-level.png
         :alt: Terminal level terminal settings.

#. Set the :guilabel:`Switch to decrypted mode to edit this setting` field to :guilabel:`Decrypted`.
#. Click :guilabel:`Add new` or edit an existing one. To do so, click the :icon:`fa-pencil`
   (:guilabel:`Undo changes`) pencil icon.
#. On the :guilabel:`Add URL` or :guilabel:`Edit URL` pop-up window, paste the :guilabel:`Event URL`
   from Odoo's :ref:`payment method form <adyen/method-creation>`.

   .. admonition:: :icon:`fa-info` Info

      The :guilabel:`Event URL` is composed of the server address, followed by
      `/pos_adyen/notification`.

#. If needed, enter a :guilabel:`Username (optional)` and :guilabel:`Password (optional)`, define if
   it is a :guilabel:`Public` or :guilabel:`Local` URL, and toggle :guilabel:`Enable encryption`
   on/off.
#. Click :guilabel:`Add URL` (or :guilabel:`Edit URL` when editing an existing one).
#. Click :guilabel:`Save` at the bottom of the page.
#. Switch to :guilabel:`Encrypted` mode.

.. _adyen/method-creation:

Odoo configuration
==================

To configure Adyen for Odoo, you need to :ref:`enable Adyen and create the payment method
<pos/terminals/configuration>`. Then, configure the Adyen-specific settings on the payment method
form:

#. Paste the following values into their corresponding fields:

   - The :ref:`generated API key <adyen/api>` into the :guilabel:`Adyen API key` field.
   - The :ref:`located terminal identifier <adyen/identifier>` into the :guilabel:`Adyen Terminal
     Identifier` field.
   - The :ref:`merchant account's name <adyen/merchant-account>` into the :guilabel:`Adyen Merchant
     Account` field.

#. :icon:`fa-clipboard` Copy the :guilabel:`Event URL` to the clipboard and paste it into your
   :ref:`Adyen account <adyen/event-urls>`.
#. Enable :guilabel:`Adyen Test Mode` if you are still testing the integration.

.. seealso::
   :doc:`../../payment_methods`

.. _adyen/tips:

Handling tips with Adyen
------------------------

To allow tipping through an Adyen terminal, enable :ref:`Tips <pos/restaurant/tips>`,
:guilabel:`Add tip through payment terminal (Adyen)`, and :ref:`Add tip after payment
<pos/restaurant/tips/add-tips-after-payment>`, if needed.

To process tips using an Adyen terminal, follow these steps:

#. :ref:`Open the POS register <pos/use/open-register>`.
#. :ref:`Place an order <pos/use/sell>`.
#. Click :ref:`Payment <pos/restaurant/bills/payment>`.
#. Select the :ref:`Adyen payment method <adyen/method-creation>`.
#. The :guilabel:`Adyen` terminal displays the transaction and prompts customers to add tips.
#. Add a tip amount on the terminal and proceed to payment.

.. tip::
   It is also possible to add :ref:`tips <pos/restaurant/tips/add-tips>` from the :ref:`POS register
   <pos/use/open-register>` before initiating the terminal payment. To do so, disable the
   :guilabel:`Add tip through payment terminal (Adyen)` option.
