======
Stripe
======

`Stripe <https://stripe.com/>`_ is available `globally
<https://support.stripe.com/questions/global-availability-for-stripe-terminal>`_ and supports both
online and in-person payment processing. For point-of-sale setups, Stripe offers a selection of
first-party and third-party `terminals <https://stripe.com/terminal/devices>`_. Additionally, it is
integrated with Tap to Pay to accept contactless payments directly on compatible Android and iOS
devices.

.. important::
   - Stripe payment terminals do not require an :doc:`IoT system </applications/general/iot>`
   - Stripe's integration works with `Stripe Terminal smart readers <https://docs.stripe.com/terminal/smart-readers>`_

.. seealso::
   - :doc:`Stripe as payment provider <../../../../finance/payment_providers/stripe>`
   - `List of payment methods supported by Stripe <https://stripe.com/payments/payment-methods>`_

Configuration
=============

To use a Stripe terminal with Odoo, you need to create a payment method directly related to the
physical device
A stripe account connected to the Odoo db using the publishable and secret keys
To add the physical device into your stripe account

Configure the payment method
----------------------------

To configure Stripe for Odoo, you need to enable Stripe and :doc:`create a new payment method
<../../payment_methods>` . Then, enter your payment terminal serial number in the :guilabel:`Stripe
Serial Number` field and click :guilabel:`Don't forget to complete Stripe connect before using this
payment method.` to access the Stripe configuration form.

.. note::
   Find your payment terminal serial number under the device or on `Stripe's dashboard
   <https://dashboard.stripe.com>`_.

Connect Stripe to Odoo
----------------------

From the Stripe configuration form,

#. Click the :guilabel:`Connect Stripe` button, and fill in the form to create your Stripe account.
#. Once the form is complete, you are automatically redirected to the previous stripe configuration
   form.
#. Click :guilabel:`Get your Secret and Publishable keys`, which redirects you to the `Stripe
   dashboard <https://dashboard.stripe.com/>`_.
#. Click on the :guilabel:`Publishable Key` and :guilabel:`Secret Key` under the :guilabel:`Token`
   column to copy the keys.
   #. Return to the Stripe configuration form and paste those in the appropriate fields.
   #. Change the state to :guilabel:`Enabled` once you are ready to go.

You already have a stripe account? Go to the `stripe dashboard <https://dashboard.stripe.com/> to
get the API keys (:guilabel:`Publishable Key` and :guilabel:`Secret Key`) manually.

#. Navigate:menuselection:`Developers --> API keys`.
#. Then, click on the :guilabel:`Publishable Key` and :guilabel:`Secret Key` under the
   :guilabel:`Token` column to copy the keys.
#. Return to the Stripe configuration form and paste those in the appropriate fields.
#. Change the state to :guilabel:`Enabled` once you are ready to go.

.. note::
   For databases hosted **On-Premise**, the :guilabel:`Connect Stripe` button does not work.
   Retrieve the API keys manually from the `Stripe dashboard <https://dashboard.stripe.com/>`_.

.. tip::
   Enable :guilabel:`DPO Pay Test Mode` to test transaction processes with a device.

Configure the payment terminal
------------------------------

If the payment terminal is unavailable in your Stripe account, you must add it manually:

#. Log into your `Stripe's dashboard <https://dashboard.stripe.com>`_ and go to
   :menuselection:`Stripe dashboard --> Payments --> Readers --> Locations`;
#. Add a location by clicking the :guilabel:`+ New` button or selecting an already created location;
#. Click the :guilabel:`+ New` button in the :guilabel:`Readers` box and fill in the required
   information.

.. note::
   You must provide a **registration code**. To retrieve that code, swipe right on your device,
   enter the admin PIN code (by default: `07139`), validate, and click :guilabel:`Generate a
   registration code`.

Swipe right on your payment terminal, click :guilabel:`Settings`, enter the admin PIN code, validate
and select your network.

.. note::
   - The user's device and the terminal must share the same network.
   - In case of a Wi-Fi connection, the network must be secured.
   - You must enter the admin PIN code to access your payment terminal settings. By default, this
     code is `07139`.

Link the payment method to a POS
--------------------------------

To add a **payment method** to your point of sale, go to :menuselection:`Point of Sale -->
Configuration --> Settings`. Select the POS, scroll down to the :guilabel:`Payments` section, and
add your payment method for **Stripe** in the :guilabel:`Payment Methods` field.
