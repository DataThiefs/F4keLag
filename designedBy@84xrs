// ==UserScript==
// @name         FakeLag
// @version      1.7.1
// @description  Fully optimized FakeLag for Hive & Lifeboat + Sounds
// @author       84xrs
// ==/UserScript==

import { defineModule, utils, registerAudio } from "@protohax/userscript";

const DING_BASE64 = "//vQRAAABSRfMLUZgAKsy/...(mevcut base64 verisi)...";

function base64ToUint8Array(base64) {
  const binary = atob(base64);
  const bytes = new Uint8Array(binary.length);
  for (let i = 0; i < binary.length; i++) {
    bytes[i] = binary.charCodeAt(i);
  }
  return bytes;
}

defineModule(
  {
    name: "FakeLag",
  },
  {
    info: {
      type: "comment",
      name: "FakeLag • Fully Optimized\nDynamic & Hive + Temp Speed/Fly + Safety + Sounds",
      icon: "info",
    },

    mode: {
      type: "enum",
      name: "Mode",
      values: ["Dynamic", "Hive"],
      def: "Hive",
    },
    delay: {
      type: "number",
      name: "Delay (ms)",
      def: 140,
      min: 50,
      max: 10000,
      step: 10,
    },
    randomize: {
      type: "boolean",
      name: "Randomize",
      def: true,
    },
    onlyMoving: {
      type: "boolean",
      name: "Only While Moving",
      def: true,
    },
    onlyOnGround: {
      type: "boolean",
      name: "Only On Ground",
      def: true,
    },
    hiveBypass: {
      type: "boolean",
      name: "Hive Bypass",
      def: true,
    },
    smartRelease: {
      type: "boolean",
      name: "Smart Release",
      def: true,
    },

    disableOnFlag: {
      type: "boolean",
      name: "Disable On Flag",
      def: true,
    },
    noLagInWater: {
      type: "boolean",
      name: "No Lag In Water",
      def: true,
    },
    randomPause: {
      type: "boolean",
      name: "Random Pause",
      def: true,
    },
    randomPauseChance: {
      type: "number",
      name: "Random Pause Chance",
      def: 0.18,
      min: 0.05,
      max: 0.40,
      step: 0.01,
    },
    noLagWhileSneaking: {
      type: "boolean",
      name: "No Lag While Sneaking",
      def: true,
    },
    humanPattern: {
      type: "boolean",
      name: "Human Pattern",
      def: true,
    },
    autoReduceOnFlag: {
      type: "boolean",
      name: "Auto Reduce After Flag",
      def: true,
    },

    tempSpeed: {
      type: "boolean",
      name: "Temp Speed Boost",
      def: false,
    },
    lagDuration: {
      type: "number",
      name: "Lag Duration (ms)",
      def: 230,
      min: 100,
      max: 10000,
      step: 20,
    },
    speedDuration: {
      type: "number",
      name: "Speed Duration (ms)",
      def: 360,
      min: 150,
      max: 10000,
      step: 50,
    },
    speedValue: {
      type: "number",
      name: "Speed Value",
      def: 1.13,
      min: 1.05,
      max: 1.30,
      step: 0.01,
    },
    strafe: {
      type: "number",
      name: "Strafe",
      def: 0.78,
      min: 0.50,
      max: 1.00,
      step: 0.01,
    },

    tempFly: {
      type: "boolean",
      name: "Temp Fly",
      def: false,
    },
    flyDuration: {
      type: "number",
      name: "Fly Duration (ms)",
      def: 400,
      min: 150,
      max: 10000,
      step: 50,
    },
    flySpeed: {
      type: "number",
      name: "Fly Speed",
      def: 0.60,
      min: 0.35,
      max: 1.10,
      step: 0.05,
    },
    flyVertical: {
      type: "number",
      name: "Fly Vertical Speed",
      def: 0.30,
      min: 0.15,
      max: 0.70,
      step: 0.05,
    },

    cooldown: {
      type: "number",
      name: "Cooldown (ms)",
      def: 4200,
      min: 0,
      max: 15000,
      step: 100,
    },

    combatCheck: {
      type: "boolean",
      name: "Combat Check",
      def: true,
    },
    combatTime: {
      type: "number",
      name: "Combat Time (ms)",
      def: 1600,
      min: 600,
      max: 4000,
      step: 100,
    },

    maxUses: {
      type: "number",
      name: "Max Uses (0 = infinite)",
      def: 0,
      min: 0,
      max: 40,
      step: 1,
    },

    notifications: {
      type: "boolean",
      name: "Notifications",
      def: true,
    },
    sounds: {
      type: "boolean",
      name: "Sounds",
      def: true,
    },

    credits: {
      type: "comment",
      name: "Created by Anon01",
    },
  },
  (ctx) => {
    let lagging = false;
    let speedActive = false;
    let flyActive = false;
    let lagTimeout = null;
    let speedTimeout = null;
    let flyTimeout = null;
    let tempActionTimeout = null;
    let boostUntil = 0;
    let flyUntil = 0;
    let cooldownUntil = 0;
    let uses = 0;
    let lastAttackTime = 0;
    let lastHurtTime = 0;
    let lastHealth = null;
    let hiveTick = 0;
    let lastToast = 0;
    let lastLagStart = 0;
    let pauseUntil = 0;
    let reducedUntil = 0;
    let patternPhase = 0;
    let dingSound = null;

    try {
      dingSound = registerAudio(base64ToUint8Array(DING_BASE64));
    } catch (err) {
      console.warn("[FakeLag] Audio register failed:", err);
    }

    const playDing = () => {
      if (!ctx.options.sounds.value || !dingSound) return;
      try {
        dingSound.play();
      } catch (err) {
        console.warn("[FakeLag] Audio play failed:", err);
      }
    };

    const toast = (msg, type = "info") => {
      if (!ctx.options.notifications.value) return;
      const now = Date.now();
      if (now - lastToast < 1000) return;
      lastToast = now;
      utils.sendToast(msg, type);
    };

    const releaseLag = (notify = false) => {
      if (!lagging && !lagTimeout) return;
      lagging = false;
      if (lagTimeout) {
        clearTimeout(lagTimeout);
        lagTimeout = null;
      }
      ctx.session.connection.removePacketQueueChecker(checker);
      ctx.session.connection.flushHeld(false);
      if (notify) toast("FakeLag OFF", "info");
    };

    const checker = {
      shouldQueue(name, _body, isIncoming, isInjected) {
        if (!lagging) return false;
        if (isIncoming || isInjected) return false;
        return name === "player_auth_input";
      },
    };

    const isInCombat = () => {
      if (!ctx.options.combatCheck.value) return false;
      const now = Date.now();
      const time = ctx.options.combatTime.value;
      return (now - lastAttackTime < time) || (now - lastHurtTime < time);
    };

    // Gerçek saldırı/etkileşim paketini dinle (boş animasyonları elemek için)
    ctx.onPacket("inventory_transaction", (packet) => {
      if (!packet.isOutgoing) return;
      if (packet.transaction_type === "item_use_on_entity") {
        lastAttackTime = Date.now();
      }
    });

    ctx.onPacket("set_entity_motion", (packet) => {
      if (!packet.isIncoming) return;
      const player = ctx.session.entityState?.localPlayer;
      if (!player || packet.runtime_entity_id !== player.runtimeId) return;
      const strength = Math.sqrt(
        packet.motion.x ** 2 + packet.motion.y ** 2 + packet.motion.z ** 2
      );
      if (strength > 0.33) lastHurtTime = Date.now();
    });

    // Sadece can azaldığında hasar say
    ctx.onPacket("set_health", (packet) => {
      if (!packet.isIncoming) return;
      const currentHealth = packet.health ?? packet.value;
      if (typeof currentHealth === "number") {
        if (lastHealth !== null && currentHealth < lastHealth) {
          lastHurtTime = Date.now();
        }
        lastHealth = currentHealth;
      }
    });

    ctx.onPacket("correct_player_move_prediction", (packet) => {
      if (!packet.isIncoming) return;
      if (ctx.options.disableOnFlag.value) {
        toast("Flag detected • FakeLag disabled", "error");
        ctx.disable();
        return;
      }
      if (ctx.options.autoReduceOnFlag.value) {
        reducedUntil = Date.now() + 8000;
        toast("Flag detected • Values reduced", "warning");
      }
    });

    const startLag = (duration) => {
      if (lagging) return false;
      if (Date.now() < cooldownUntil) return false;
      if (Date.now() < pauseUntil) return false;
      if (isInCombat()) return false;
      if (Date.now() - lastLagStart < 800) return false;

      if (ctx.options.maxUses.value > 0 && uses >= ctx.options.maxUses.value) {
        toast("Max uses reached • Disabled", "error");
        ctx.disable();
        return false;
      }

      if (Date.now() < reducedUntil) duration = Math.min(duration, 160);

      lagging = true;
      uses++;
      lastLagStart = Date.now();
      ctx.session.connection.addPacketQueueChecker(checker);

      const seconds = (duration / 1000).toFixed(2);
      toast(`FakeLag ON • ${seconds}s`, "warning");

      if (lagTimeout) clearTimeout(lagTimeout);
      lagTimeout = setTimeout(() => {
        releaseLag(true);
        cooldownUntil = Date.now() + ctx.options.cooldown.value;
      }, duration);

      return true;
    };

    const startTempSpeed = () => {
      if (speedActive) return;
      speedActive = true;
      boostUntil = Date.now() + ctx.options.speedDuration.value;
      toast(`Temp Speed ON • ${(ctx.options.speedDuration.value / 1000).toFixed(2)}s`, "success");
      if (speedTimeout) clearTimeout(speedTimeout);
      speedTimeout = setTimeout(() => {
        speedActive = false;
        speedTimeout = null;
        toast("Temp Speed OFF", "info");
      }, ctx.options.speedDuration.value);
    };

    const startTempFly = () => {
      if (flyActive) return;
      flyActive = true;
      flyUntil = Date.now() + ctx.options.flyDuration.value;
      toast(`Temp Fly ON • ${(ctx.options.flyDuration.value / 1000).toFixed(2)}s`, "success");
      if (flyTimeout) clearTimeout(flyTimeout);
      flyTimeout = setTimeout(() => {
        flyActive = false;
        flyTimeout = null;
        toast("Temp Fly OFF", "info");
      }, ctx.options.flyDuration.value);
    };

    const clearAllTimers = () => {
      if (lagTimeout) {
        clearTimeout(lagTimeout);
        lagTimeout = null;
      }
      if (speedTimeout) {
        clearTimeout(speedTimeout);
        speedTimeout = null;
      }
      if (flyTimeout) {
        clearTimeout(flyTimeout);
        flyTimeout = null;
      }
      if (tempActionTimeout) {
        clearTimeout(tempActionTimeout);
        tempActionTimeout = null;
      }
    };

    ctx.onEnable(() => {
      clearAllTimers();
      lagging = false;
      speedActive = false;
      flyActive = false;
      boostUntil = 0;
      flyUntil = 0;
      cooldownUntil = 0;
      uses = 0;
      lastAttackTime = 0;
      lastHurtTime = 0;
      lastHealth = null;
      hiveTick = 0;
      lastToast = 0;
      lastLagStart = 0;
      pauseUntil = 0;
      reducedUntil = 0;
      patternPhase = 0;
      toast("FakeLag enabled", "success");
      playDing();
    });

    ctx.on("movement_tick", (state) => {
      const now = Date.now();
      hiveTick++;

      // Aktif lag varsa Smart Release kontrolünü önce çalıştır
      if (lagging) {
        if (ctx.options.smartRelease.value) {
          if (!state.onGround || Math.abs(state.motion.y) > 0.24) {
            releaseLag(false);
            cooldownUntil = Date.now() + ctx.options.cooldown.value;
          }
        }
        return;
      }

      if (ctx.options.tempSpeed.value && speedActive && now < boostUntil) {
        if (state.isMoving && state.onGround) {
          let target = ctx.options.speedValue.value;
          if (now < reducedUntil) target = Math.min(target, 1.09);
          state.strafe(target, ctx.options.strafe.value);
        }
      }

      if (ctx.options.tempFly.value && flyActive && now < flyUntil) {
        let hSpeed = ctx.options.flySpeed.value;
        let vSpeed = ctx.options.flyVertical.value;
        if (now < reducedUntil) {
          hSpeed *= 0.85;
          vSpeed *= 0.85;
        }
        if (state.isMoving) state.strafe(hSpeed, ctx.options.strafe.value);

        if (state.isJumping) {
          state.setMotion({
            x: state.motion.x * 0.96,
            y: vSpeed,
            z: state.motion.z * 0.96,
          });
        } else if (state.isSneaking) {
          state.setMotion({
            x: state.motion.x * 0.96,
            y: -vSpeed * 0.75,
            z: state.motion.z * 0.96,
          });
        } else {
          state.setMotion({
            x: state.motion.x,
            y: 0,
            z: state.motion.z,
          });
        }
      }

      if (ctx.options.onlyMoving.value && !state.isMoving) return;
      if (ctx.options.onlyOnGround.value && !state.onGround) return;
      if (ctx.options.noLagWhileSneaking.value && state.isSneaking) return;
      if (now < cooldownUntil) return;
      if (now < pauseUntil) return;
      if (isInCombat()) return;

      if (ctx.options.noLagInWater.value && (state.isInWater || state.inWater)) {
        return;
      }

      if (ctx.options.randomPause.value && Math.random() < ctx.options.randomPauseChance.value) {
        pauseUntil = now + 600 + Math.random() * 900;
        return;
      }

      let delay = ctx.options.delay.value;
      const mode = ctx.options.mode.value;

      if (ctx.options.humanPattern.value) {
        patternPhase++;
        if (patternPhase % 7 < 3) delay *= 0.75;
        else delay *= 1.15;
      }

      if (mode === "Dynamic") {
        const motion = state.motion;
        const speed = Math.sqrt(motion.x * motion.x + motion.z * motion.z);
        if (speed > 0.34) delay *= 0.68;
        else if (speed < 0.14) delay *= 1.18;
        if (ctx.options.randomize.value) delay += (Math.random() - 0.5) * 42;
      }

      if (mode === "Hive") {
        delay = Math.min(delay, 155);
        if (ctx.options.randomize.value) delay += (Math.random() - 0.5) * 22;
        if (ctx.options.hiveBypass.value) {
          delay = Math.min(delay, 135);
          if (hiveTick % 4 !== 0) return;
          if (Math.random() > 0.42) return;
        } else {
          if (Math.random() > 0.58) return;
        }
        if (state.motion.y < -0.40) return;
      }

      if (ctx.options.tempSpeed.value || ctx.options.tempFly.value) {
        const started = startLag(ctx.options.lagDuration.value);
        if (started) {
          if (tempActionTimeout) clearTimeout(tempActionTimeout);
          tempActionTimeout = setTimeout(() => {
            tempActionTimeout = null;
            if (ctx.options.tempSpeed.value) startTempSpeed();
            if (ctx.options.tempFly.value) startTempFly();
          }, 45);
        }
      } else {
        startLag(Math.max(45, Math.min(delay, 10000)));
      }
    });

    ctx.onDisable(() => {
      clearAllTimers();
      releaseLag(false);

      speedActive = false;
      flyActive = false;
      boostUntil = 0;
      flyUntil = 0;
      cooldownUntil = 0;
      uses = 0;
      lastAttackTime = 0;
      lastHurtTime = 0;
      lastHealth = null;
      hiveTick = 0;
      lastToast = 0;
      lastLagStart = 0;
      pauseUntil = 0;
      reducedUntil = 0;
      patternPhase = 0;

      toast("FakeLag disabled", "info");
      playDing();
    });
  },
);
