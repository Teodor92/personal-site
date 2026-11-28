---
title: 'Moving my alarm into Home Assistant, and dropping its subscription'
description: 'My alarm had its own app, its own cloud and its own bill. Here is what changed when it moved into Home Assistant with everything else, and what it saved.'
pubDate: 2026-11-28T10:00:00+02:00
draft: false
tags:
  - homelab
  - Home Assistant
  - smart home
pillar: homelab
---

For a long time, the house had one holdout. Lights, heating, the cameras on the balcony, the plant sensors, all of it answered to a single dashboard. The alarm did not. To arm it on the way out, or check it from bed, I opened BlueEye, Paradox's app for the panel, waited for it to reach a cloud server somewhere, and then waited for the cloud to reach my own living room. One more icon, one more login, one more thing that only existed to talk to a box already bolted to my wall. And it was the one gadget that charged a yearly fee just to reach it from my phone.

Over a couple of evenings I moved the alarm into [Home Assistant](/blog/my-homelab-runs-on-mcp/), the same place everything else already lives. The panel itself did not change, the keypad on the wall still works exactly as it did, and nothing about how the alarm protects the house is different. What changed is where I control it from, what it can tell me, and the fact that I no longer go through a company's server to arm my own alarm from my own sofa.

> **Key takeaways**
>
> - A separate vendor app for one device is a small tax you pay every single day. Folding the alarm into the dashboard that already runs the house removed a login and a loading spinner, and a yearly bill with them.
> - With local control, the alarm answers to my home network. Arming from the sofa no longer makes a round trip out to someone else's server and back.
> - The biggest everyday win was notifications I could shape myself, with no subscription: plain-language alerts that say who changed the alarm and when, and a loud, impossible-to-miss alert, one I defined, if it ever goes off.
> - This reused hardware I already owned and a hub that was already running, so the running cost went down.

## The friction was small, and it was constant

None of this was broken, and BlueEye is a capable app. It arms and disarms from your phone, keeps an events log, sends push alerts, handles several users with their own permissions, and even drives Paradox's own cameras and video doorbell. But it was still a separate app for a single device. Every arm and disarm meant switching contexts: leave whatever I was doing, find the icon, wait for the handshake with the cloud, tap the thing, wait again. On a good connection it was a few seconds. On a bad one, standing in the doorway with my hands full, it was the longest few seconds of the morning.

The bigger problem was that the alarm lived on its own island. I could not glance at one screen and know the state of the whole house. Most of what makes a smart home useful is the parts knowing about each other, and the alarm knew about none of them.

Two things grated more than the extra icon. The features I actually leaned on, remote access and push alerts, sat behind a yearly subscription. And BlueEye only ever spoke Paradox. It could marshal Paradox sensors, Paradox cameras and a Paradox doorbell, but not the lights, the balcony cameras or the heating, because none of those are Paradox, so the one app meant to watch the house only ever saw a slice of it.

<svg viewBox="0 0 920 560" role="img" aria-labelledby="ba-title ba-desc" style="width:100%;height:auto" xmlns="http://www.w3.org/2000/svg">
  <title id="ba-title">Before and after: moving the alarm into Home Assistant</title>
  <desc id="ba-desc">Before, a phone reaches the alarm by going out to Paradox's cloud and back. After, one local Home Assistant hub controls the alarm alongside lights, cameras and heating inside the home network.</desc>
  <style>
    .d1-name{font-family:var(--font-sans);font-weight:700;fill:var(--ink);}
    .d1-sub{font-family:var(--font-mono);fill:var(--fg-muted);}
    .d1-eyebrow{font-family:var(--font-mono);fill:var(--fg-muted);letter-spacing:.14em;}
    .d1-alab{font-family:var(--font-mono);fill:var(--fg-muted);letter-spacing:.05em;}
    .d1-zlab{font-family:var(--font-mono);letter-spacing:.08em;}
    .d1-leg{font-family:var(--font-mono);fill:var(--fg-muted);letter-spacing:.03em;}
    .d1-mk{fill:var(--ink);}
    .d1-shadow{fill:var(--ink);}
    .d1-paper{fill:var(--bg-raised);stroke:var(--ink);stroke-width:3;}
    .d1-ext{fill:var(--bg-sunk);stroke:var(--fg-muted);stroke-width:2;}
    .d1-arrow{fill:none;stroke:var(--ink);stroke-width:2;}
    .d1-zone{fill:none;stroke:var(--fg-muted);stroke-width:1.5;stroke-dasharray:6,6;opacity:.6;}
    .d1-net{fill:var(--lab);fill-opacity:.04;stroke:var(--lab);stroke-opacity:.45;stroke-width:1.5;}
    .d1-ha{fill:var(--bg-raised);fill:color-mix(in srgb,var(--lab) 12%,var(--bg-raised));stroke:var(--lab);stroke-width:3;}
    .d1-mask{fill:var(--bg);}
    .d1-bt{fill:#161310;}
    .d1-pink{fill:var(--pink);stroke:var(--ink);stroke-width:3;}
    .d1-yellow{fill:var(--yellow);stroke:var(--ink);stroke-width:3;}
    .d1-cyan{fill:var(--cyan);stroke:var(--ink);stroke-width:3;}
    .d1-green{fill:var(--green);stroke:var(--ink);stroke-width:3;}
  </style>
  <defs>
    <marker id="d1a" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path class="d1-mk" d="M0,0 L10,5 L0,10 z"/>
    </marker>
  </defs>
  <text class="d1-eyebrow" x="32" y="46" font-size="11">BEFORE</text>
  <rect class="d1-zone" x="28" y="178" width="376" height="326" rx="12"/>
  <line x1="28" y1="158" x2="404" y2="158" stroke="var(--fg-muted)" stroke-opacity="0.55" stroke-width="1.5" stroke-dasharray="7,6"/>
  <path class="d1-arrow" d="M108,396 L108,117 Q108,109 116,109 L146,109" marker-end="url(#d1a)"/>
  <path class="d1-arrow" d="M300,109 L316,109 Q324,109 324,117 L324,396" marker-end="url(#d1a)"/>
  <rect class="d1-ext" x="146" y="80" width="154" height="58" rx="10"/>
  <text class="d1-name" x="223" y="105" text-anchor="middle" font-size="14">Paradox cloud</text>
  <text class="d1-sub" x="223" y="123" text-anchor="middle" font-size="10">SWAN subscription</text>
  <rect class="d1-shadow" x="52" y="400" width="120" height="64" rx="10"/>
  <rect class="d1-paper" x="48" y="396" width="120" height="64" rx="10"/>
  <text class="d1-name" x="108" y="432" text-anchor="middle" font-size="14">Phone</text>
  <rect class="d1-shadow" x="262" y="400" width="132" height="64" rx="10"/>
  <rect class="d1-paper" x="258" y="396" width="132" height="64" rx="10"/>
  <text class="d1-name" x="324" y="432" text-anchor="middle" font-size="14">Alarm panel</text>
  <rect class="d1-mask" x="36" y="149" width="74" height="17"/>
  <text class="d1-zlab" x="42" y="162" font-size="10" fill="var(--fg-muted)">INTERNET</text>
  <rect class="d1-mask" x="114" y="243" width="30" height="16"/>
  <text class="d1-alab" x="129" y="255" text-anchor="middle" font-size="9">OUT</text>
  <rect class="d1-mask" x="286" y="243" width="34" height="16"/>
  <text class="d1-alab" x="303" y="255" text-anchor="middle" font-size="9">BACK</text>
  <rect class="d1-mask" x="40" y="489" width="92" height="16"/>
  <text class="d1-zlab" x="44" y="501" font-size="10" fill="var(--fg-muted)">MY HOME</text>
  <text class="d1-eyebrow" x="498" y="46" font-size="11">AFTER</text>
  <rect class="d1-net" x="476" y="70" width="430" height="434" rx="12"/>
  <path class="d1-arrow" d="M578,281 L596,281" marker-end="url(#d1a)"/>
  <path class="d1-arrow" d="M736,256 L748,256 L748,146 Q748,138 756,138 L812,138" marker-end="url(#d1a)"/>
  <path class="d1-arrow" d="M736,272 L764,272 L764,226 Q764,218 772,218 L812,218" marker-end="url(#d1a)"/>
  <path class="d1-arrow" d="M736,290 L780,290 L780,298 L812,298" marker-end="url(#d1a)"/>
  <path class="d1-arrow" d="M736,304 L796,304 L796,370 Q796,378 804,378 L812,378" marker-end="url(#d1a)"/>
  <rect class="d1-shadow" x="486" y="256" width="96" height="60" rx="10"/>
  <rect class="d1-paper" x="482" y="252" width="96" height="60" rx="10"/>
  <text class="d1-name" x="530" y="288" text-anchor="middle" font-size="14">Phone</text>
  <rect class="d1-shadow" x="600" y="242" width="140" height="84" rx="10"/>
  <rect class="d1-ha" x="596" y="238" width="140" height="84" rx="10"/>
  <text class="d1-name" x="666" y="276" text-anchor="middle" font-size="15">Home Assistant</text>
  <text class="d1-sub" x="666" y="296" text-anchor="middle" font-size="10" fill="var(--lab)">one dashboard</text>
  <rect class="d1-shadow" x="816" y="114" width="84" height="56" rx="10"/>
  <rect class="d1-pink" x="812" y="110" width="84" height="56" rx="10"/>
  <text class="d1-name d1-bt" x="854" y="143" text-anchor="middle" font-size="13">Alarm</text>
  <rect class="d1-shadow" x="816" y="194" width="84" height="56" rx="10"/>
  <rect class="d1-yellow" x="812" y="190" width="84" height="56" rx="10"/>
  <text class="d1-name d1-bt" x="854" y="223" text-anchor="middle" font-size="13">Lights</text>
  <rect class="d1-shadow" x="816" y="274" width="84" height="56" rx="10"/>
  <rect class="d1-cyan" x="812" y="270" width="84" height="56" rx="10"/>
  <text class="d1-name d1-bt" x="854" y="303" text-anchor="middle" font-size="13">Cameras</text>
  <rect class="d1-shadow" x="816" y="354" width="84" height="56" rx="10"/>
  <rect class="d1-green" x="812" y="350" width="84" height="56" rx="10"/>
  <text class="d1-name d1-bt" x="854" y="383" text-anchor="middle" font-size="13">Heating</text>
  <rect class="d1-mask" x="492" y="489" width="156" height="16"/>
  <text class="d1-zlab" x="500" y="501" font-size="10" fill="var(--lab)">MY HOME NETWORK</text>
  <rect class="d1-ha" x="32" y="528" width="20" height="14" rx="3"/>
  <text class="d1-leg" x="60" y="539" font-size="10">Home Assistant</text>
  <rect class="d1-pink" x="214" y="528" width="12" height="14" rx="2" stroke-width="1.5"/>
  <rect class="d1-yellow" x="228" y="528" width="12" height="14" rx="2" stroke-width="1.5"/>
  <rect class="d1-cyan" x="242" y="528" width="12" height="14" rx="2" stroke-width="1.5"/>
  <rect class="d1-green" x="256" y="528" width="12" height="14" rx="2" stroke-width="1.5"/>
  <text class="d1-leg" x="276" y="539" font-size="10">my devices</text>
  <rect class="d1-ext" x="410" y="528" width="20" height="14" rx="3"/>
  <text class="d1-leg" x="438" y="539" font-size="10">outside my home</text>
</svg>

*Before, the alarm spoke to Paradox's cloud and I spoke to a separate app. After, it is one local dashboard, next to everything else, with no trip out to the internet to let me into my own house.*

## What actually changed

| Aspect | Before | After |
| --- | --- | --- |
| Where I control it | BlueEye, a separate Paradox app | The dashboard that already runs the house |
| How the request travels | Phone → Paradox cloud → home | Phone → my home network → panel |
| What the app can see | Only Paradox devices | The alarm, alongside the lights, cameras and heating |
| What it costs to run | About $60 a year | Nothing extra, on hardware I already owned |

The controls now sit on the home screen I look at anyway. Arm fully when we leave, set it to a lighter "stay" mode in the evening when we are home but want the perimeter watched, or disarm, all from the same tiles as everything else. No separate app, no second login.

Because it runs on my own network, when I am home the request does not leave the building. When I armed it through the old app from the sofa, the tap went out to a cloud server and came back before anything happened at home. Now it is a local conversation between my phone, the hub and the panel. It is faster, and it would keep working even if Paradox's cloud had a bad day.

## The part I did not expect to care about: notifications

BlueEye pushed alerts too, on the subscription. The difference is that in Home Assistant the alerts are mine: I wrote the wording, I chose which events stay calm and which one screams, and they reach both our phones with nothing extra to pay. When the alarm is armed or disarmed, a notification lands on our phones saying which mode it is now in, who changed it, and when. "Disarmed by Teodor, 15:48." That one line answers the small questions: did someone get home safe, is it set for the night, did I forget to arm it again.

And if the alarm is ever actually triggered, that message is a critical alert: the kind that overrides a silenced phone and a focus mode and makes noise anyway. Everyday notifications stay quiet, and the one that matters is loud. I built that difference myself in an afternoon.

<svg viewBox="0 0 1000 400" role="img" aria-labelledby="nf-title nf-desc" style="width:100%;height:auto" xmlns="http://www.w3.org/2000/svg">
  <title id="nf-title">How an alarm event becomes a notification</title>
  <desc id="nf-desc">The alarm changes state, a rule in Home Assistant works out who did it and when, and a notification reaches our phones; a triggered alarm instead sends a loud critical alert.</desc>
  <style>
    .d2-name{font-family:var(--font-sans);font-weight:700;fill:var(--ink);}
    .d2-sub{font-family:var(--font-mono);fill:var(--fg-muted);}
    .d2-alab{font-family:var(--font-mono);letter-spacing:.05em;}
    .d2-leg{font-family:var(--font-mono);fill:var(--fg-muted);letter-spacing:.03em;}
    .d2-mk{fill:var(--ink);}
    .d2-shadow{fill:var(--ink);}
    .d2-paper{fill:var(--bg-raised);stroke:var(--ink);stroke-width:3;}
    .d2-arrow{fill:none;stroke:var(--ink);stroke-width:2;}
    .d2-arrow-strong{fill:none;stroke:var(--ink);stroke-width:2.5;}
    .d2-ha{fill:var(--bg-raised);fill:color-mix(in srgb,var(--lab) 12%,var(--bg-raised));stroke:var(--lab);stroke-width:3;}
    .d2-pink{fill:var(--pink);stroke:var(--ink);stroke-width:3;}
    .d2-mask{fill:var(--bg);}
    .d2-bt{fill:#161310;}
  </style>
  <defs>
    <marker id="d2a" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path class="d2-mk" d="M0,0 L10,5 L0,10 z"/>
    </marker>
  </defs>
  <path class="d2-arrow" d="M184,200 L228,200" marker-end="url(#d2a)"/>
  <path class="d2-arrow" d="M388,200 L440,200" marker-end="url(#d2a)"/>
  <path class="d2-arrow-strong" d="M486,154 L486,131 L604,131" marker-end="url(#d2a)"/>
  <path class="d2-arrow" d="M486,246 L486,291 L604,291" marker-end="url(#d2a)"/>
  <path class="d2-arrow" d="M810,131 L832,131 L832,188 L860,188" marker-end="url(#d2a)"/>
  <path class="d2-arrow" d="M810,291 L844,291 L844,212 L860,212" marker-end="url(#d2a)"/>
  <rect class="d2-shadow" x="36" y="162" width="152" height="84" rx="10"/>
  <rect class="d2-paper" x="32" y="158" width="152" height="84" rx="10"/>
  <text class="d2-name" x="108" y="184" text-anchor="middle" font-size="14">Alarm changes</text>
  <text class="d2-name" x="108" y="202" text-anchor="middle" font-size="14">state</text>
  <text class="d2-sub" x="108" y="221" text-anchor="middle" font-size="8.5">armed / stay /</text>
  <text class="d2-sub" x="108" y="234" text-anchor="middle" font-size="8.5">disarmed / triggered</text>
  <rect class="d2-shadow" x="232" y="154" width="160" height="100" rx="10"/>
  <rect class="d2-ha" x="228" y="150" width="160" height="100" rx="10"/>
  <text class="d2-name" x="308" y="190" text-anchor="middle" font-size="15">Home Assistant</text>
  <text class="d2-name" x="308" y="208" text-anchor="middle" font-size="15">rule</text>
  <text class="d2-sub" x="308" y="228" text-anchor="middle" font-size="10" fill="var(--lab)">works out who + when</text>
  <polygon class="d2-paper" points="486,152 534,200 486,248 438,200"/>
  <text class="d2-name" x="486" y="204" text-anchor="middle" font-size="12">triggered?</text>
  <rect class="d2-shadow" x="608" y="96" width="206" height="78" rx="10"/>
  <rect class="d2-pink" x="604" y="92" width="206" height="78" rx="10"/>
  <text class="d2-name d2-bt" x="707" y="126" text-anchor="middle" font-size="15">Critical alert</text>
  <text class="d2-sub d2-bt" x="707" y="146" text-anchor="middle" font-size="10">overrides silent + focus</text>
  <rect class="d2-shadow" x="608" y="256" width="206" height="78" rx="10"/>
  <rect class="d2-paper" x="604" y="252" width="206" height="78" rx="10"/>
  <text class="d2-name" x="707" y="286" text-anchor="middle" font-size="15">Notification</text>
  <text class="d2-sub" x="707" y="306" text-anchor="middle" font-size="10">&#8220;Disarmed by Teodor, 15:48&#8221;</text>
  <rect class="d2-shadow" x="864" y="164" width="108" height="80" rx="10"/>
  <rect class="d2-paper" x="860" y="160" width="108" height="80" rx="10"/>
  <text class="d2-name" x="914" y="205" text-anchor="middle" font-size="14">Our phones</text>
  <rect class="d2-mask" x="190" y="178" width="36" height="16"/>
  <text class="d2-alab" x="208" y="190" text-anchor="middle" font-size="9" fill="var(--fg-muted)">EVENT</text>
  <rect class="d2-mask" x="536" y="112" width="74" height="16"/>
  <text class="d2-alab" x="570" y="124" text-anchor="middle" font-size="9" fill="var(--lab)">TRIGGERED</text>
  <rect class="d2-mask" x="540" y="299" width="58" height="16"/>
  <text class="d2-alab" x="569" y="311" text-anchor="middle" font-size="9" fill="var(--fg-muted)">ROUTINE</text>
  <rect class="d2-ha" x="232" y="366" width="20" height="14" rx="3"/>
  <text class="d2-leg" x="260" y="377" font-size="10">Home Assistant rule</text>
  <rect class="d2-pink" x="440" y="366" width="20" height="14" rx="3"/>
  <text class="d2-leg" x="468" y="377" font-size="10">critical alert</text>
  <rect class="d2-paper" x="604" y="366" width="20" height="14" rx="3"/>
  <text class="d2-leg" x="632" y="377" font-size="10">routine notification</text>
</svg>

*Every arm, disarm or trigger becomes a plain-language notification that says who and when. Routine events stay quiet and informative; a real trigger comes through loud.*

## The savings

Two things got cheaper, and neither of them was a gadget I had to buy.

The first is the obvious one. BlueEye's remote access and push alerts run on Paradox's SWAN service, a yearly fee of about $60, and that is the bill moving control onto my own network retired. I do still pay for Home Assistant Cloud, but that one feels less like a subscription than a donation to a project I lean on daily: it is optional, I could swap it for a self-hosted tunnel tomorrow, and it is not a toll on reaching one device the way SWAN was. When I am away from home, I reach the alarm the same way I already reach the rest of the house.

The second: this did not require new hardware. The module that lets the panel talk to a network was already on the wall, and the hub that runs the rest of the house was already humming away in a cupboard. So the "upgrade" was mostly a matter of pointing things I already owned at each other. The running cost went down, and the up-front cost was my own time.

## The trade-offs

I now own the uptime. With BlueEye, if something broke it was someone else's problem to fix. Now it is mine. The reassuring part is that the alarm itself never depended on any of this: the panel and the keypad on the wall work entirely on their own, armed or disarmed, whether or not my hub is awake. The dashboard and the notifications are a convenience layer on top.

Setup was not instant. It took a couple of evenings of patient fiddling to get everything talking cleanly, and if you have never run a home hub before, this is a real project. Nothing was torn out, either: the panel and keypad are untouched, and BlueEye is still installed if I ever want to switch back. Only one app can hold the panel at a time, so it is one or the other, not both at once.

And notifications are only as reliable as my phone and my hub being reachable, which is true of any app on your phone, vendor or otherwise.

## Would I do it again?

Yes, and the reason is boring. The alarm stopped being a special case. It is now just another thing the house knows about, on the screen I already use, telling me what I want to know without being asked, for less than it cost before.

If you want the wider tour of what runs this setup, it is all on my [uses page](/uses/), and the alarm now sits in the middle of it.
