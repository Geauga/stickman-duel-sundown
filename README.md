# Stickman Duel — Sundown

Open index.html in a desktop browser. No installation or internet connection is needed. Press Space for solo play or click **2 Players** for a shared keyboard match. The first player to win five rounds wins the match.

- P1 moves with Left and Right, jumps with Up, drops or crouches with Down, and fires with L.
- P2 moves with A and D, jumps with W, drops or crouches with S, and fires with F.
- Tap jump twice to double jump. Hold fire for automatic shots aimed at the opponent's current position. Jump to dodge incoming fire.
- Collect a golden plus for five shots with a Scatter or Rail weapon. Platforms allow shots through.
- P pauses, R resets, and Space starts a rematch. Changing the arena or mode resets the score.

All graphics are drawn in Canvas. The game uses a fixed 60 Hz simulation and has no external dependencies.

## Close combat and arenas

P1 punches with K and kicks with J. P2 punches with G and kicks with H. Hold to repeat. Punches deal 21 damage with a short recovery. Kicks reach farther, deal 36 damage and launch the opponent, but take longer to land and recover. Attacks share a cooldown with gunfire. The CPU can fight up close too.

Choose Sunset Ridge, Lunar Port, Jade Pass, Frost Spire, Ember Pit, Neon Grid or Eclipse from the arena menu. Changing arenas starts a fresh match.

## Play online with a friend

Open [Stickman Duel](https://geauga.github.io/stickman-duel-sundown/) on both computers. Choose **Online**.

1. The host chooses **Create room** and sends the eight-character code privately to a friend.
2. The friend enters the code and chooses **Join**. The match starts automatically.
3. The host plays P1 with the arrows and L/K/J. The guest plays P2 with WASD and F/G/H. Only the host changes maps, pauses, restarts or starts a rematch.
4. Keep the host tab active. If a player leaves, create a fresh room to play again.

Online play loads PeerJS 1.5.5 from jsDelivr and uses PeerJS Cloud for signaling. The host simulates the match and exchanges snapshots and guest controls over WebRTC. Only share codes with trusted friends. A peer connection may expose your IP address to the other player. Restrictive networks can block connections. Try a different network if joining times out. Offline modes do not load PeerJS.
