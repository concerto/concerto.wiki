Our goal is to create a common firmware image for the Concerto2 Player. This page is still at the draft stage. It is divided into two sections: information about the operation of the player, and information about the components of its software.

# Functionality

## Configuration

The following is a list of things that need to be configured on the screen:

* Instance URL
* Unique identifier
* Possibly, a security token or private key
* On/off hours
* Video settings
* Network and audio settings

### Connectivity

At the first boot, the screen will need to be given an instance url by the user. This could happen in several ways:

* Locally, with keyboard and mouse (perhaps using a localhost webform)
* Locally, via serial cable
* Remotely, via webpage, ssh, etc. (IP would need to be shown on screen)

At the same time, any non-default network configuration, as well as security configuration, should be entered. Once complete, it may be desirable to disable certain modes of access. Potentially, a unique password could be generated to allow reconfiguration at a later point in time.

This entire step could be bypassed if you generate a custom firmware image containing connectivity information for your Concerto install. This might make sense in cases where a large number of screens were to be deployed.

### Player setup

The next steps in configuring the software could happen in a variety of ways. Here is one proposal; feel free to add your ideas.

1. Player contacts server, sending some basic information about itself (including display info).
2. Server stores this information as an incomplete "Player", returns a temporary ID code to be displayed on the screen.
3. Administrator logs in, navigates to screen setup wizard, where the temporary ID code will be displayed in a list.
4. Administrator answers questions that will aid in determining optimal display settings. Configuration files are generated. This may or may not include firmware updates.
5. The Administrator is then prompted to link to set up a new Screen, and configure templates, subscriptions, etc.
5. The player is polling for the files, downloads and verifies them, and updates itself accordingly. Once configured, it will redirect its web browser to the concerto player, which will begin operation as soon as the Screen is configured. see "Playing Concerto" below.

## Playing Concerto

The end goal is to launch a full-screen web browser. After configuration, it should fetch the screen display webpage from the approrpriate instance, and javascript within the browser will manage the multimedia experience.

## Monitoring

By visiting the administrator control panel, some data about the player should be available (incomplete list):

* Connectivity (last request)
* Uptime

It may also be desirable for the Player's local webserver to be accessible in a read-only mode which would provide information to assist in debugging connectivity.

## Security

There are various levels of security to consider:

1. Server verification
2. Client verification
3. Disclosure prevention

### Server verification

The screen must be able to verify the identity of the server, so that unauthorized content and configuration data are not received. Further, important messages could be signed to make sure that the data hasn't been modified in transit.

### Client verification

It may be desirable that the server be able to verify the identity of the screen. This may not be required in all cases, but potential features like screen status reporting will benefit from this level of security.

One way to accomplish this may be adding a signature to requests. In an SSL environment, that key could be generated and via HTTPS during configuration. In an unencrypted environment, the user could type it in on one side or the other.

### Encryption

It may be desirable that all communications are encrypted end-to-end to prevent eavesdropping that might disclose private content or sensitive configuration information.

The most obvious solution is SSL. The downsides, of course, are dealing with certificates and the increased processing required.

# Components

## Operating System

As with Concerto V1, the computers will be loaded with a linux-based operating system. It will need to be capable of being updated remotely (though the actual mechanism might exist at the OS level or a higher level).

One of the key OS-level challenges will be video interface configuration. 

## Web Browser

The web browser must be launched in full-screen mode, and the cursor must be hidden. Important considerations for the browser will be performance and possible support for multimedia (flash or HTML video, audio).

## Configuration server

This is a new idea since Concerto V1. The proposal is to use a lightweight local webserver to manage configuration. It would be the homepage for the browser, and once the system is configured, it would automatically redirect to the player on the appropriate domain when accessed from localhost.

## Local control daemon

This process would be responsible for launching and monitoring the web browser, as well as turning the screen on and off. It will also likely have responsibilities related to configuration and firmware updates; these functions may or may not be tied in with the configuration server.