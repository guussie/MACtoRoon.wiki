## Welcome to the MACtoRoon wiki!

This Wiki describes a method to stream music from a Mac to an audio device that can render audio streams.

The ultimate objective is to stream from a Mac to Roon and use Roon to stream to the Roon audio renderers.

### Streaming audio from the Mac

First you need to install a virtual audio device with Soundflower.

[Soundflower](https://github.com/mattingalls/Soundflower)

You will need to set Soundflower(2ch) as your sound output device. You can also create a virtual multiple output device using the Audio Midi Setup app.

Set your audio to be played through a virtual Soundflower (2ch) device or a multiple output device that includes the Soundfloweer device.

Then you need to set up actually streaming.

This can easily be done with an App available from the Mac App Store: Stream Server

[Stream Server](https://apps.apple.com/be/app/stream-server/id1483839735?mt=12)

Set up this server to capture the audio from the Soundflower virtual device.

Note that you can only start the server when something is actually playing through the Soundflower device. I typically try it playing a MixCloud stream.

### Streaming to MinimServer and stream through MinimStreamer

Install MinimServer on your NAS device:

[MinimServer](http://www.minimserver.com)

You will need a license to install the optional MinimStreamer package.

On the NAS drive that you have specified for MinimServer, create an m3u file as follows:

 sudo nano iMac.m3u
 
 #EXTM3U
 #EXTINF:-1,[iMac;mp3] iMac 
 http://www.xxx.yyy.zzz:8000/stream.mp3

www.xxx.yyy.zzz is the IP address of the Mac machine from where you want to stream.

Now the stream that you set up earlier will be captured by MinimServer and will be re-streamed by MinumStreamer.

Your stream will be advertised as iMac, in this case, but you can change that.


### Play the stream on your renderer

The team that you created in the previous steps can now be played on a OpenHome renderer such as a Linn DS player or a Lumin player.

You can also turn any uPnP device, such as a Devialet Expert Pro, as an OpenHome device using BubbleuPnP, typically installed on a Raspberry Pi.

[BubbleuPnP](https://bubblesoftapps.com/bubbleupnpserver2/)

Now you can play all the content on your NAS including the stream created in the previous steps and control everything with Linn Kazoo on your phone, tablet, laptop or desktop (www.linn.co.uk).

What you can't do, however, is use this stream in Roon and therefore it will not be able to play this stream on several devices at the same time.


### Send the stream to Roon

As far as I know, there is no solution for this yet.



  