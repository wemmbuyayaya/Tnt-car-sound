package com.tntcartsound;

import java.util.ArrayList;
import java.util.List;
import net.minecraft.client.Minecraft;
import net.minecraft.client.multiplayer.ClientLevel;
import net.minecraft.resources.Identifier;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.sounds.SoundSource;
import net.minecraft.world.entity.vehicle.minecart.MinecartTNT;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.Vec3;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public final class CartTracker {
	private static final Logger LOGGER = LoggerFactory.getLogger("tntcartsound");
	public static final SoundEvent SOUND = SoundEvent.createVariableRangeEvent(
			Identifier.fromNamespaceAndPath("tntcartsound", "explode"));
	private static final long MEMORY_MS = 1500;

	private record Seen(Vec3 pos, long time) {}

	private static final List<Seen> seen = new ArrayList<>();

	private CartTracker() {}

	public static void tick() {
		Minecraft mc = Minecraft.getInstance();
		ClientLevel level = mc.level;
		long now = System.currentTimeMillis();
		seen.removeIf(s -> now - s.time() > MEMORY_MS);
		if (level == null || mc.player == null) {
			seen.clear();
			return;
		}
		AABB area = AABB.ofSize(mc.player.position(), 300.0, 400.0, 300.0);
		for (MinecartTNT cart : level.getEntitiesOfClass(MinecartTNT.class, area)) {
			seen.add(new Seen(cart.position(), now));
		}
	}

	public static void onExplosion(Vec3 center) {
		long now = System.currentTimeMillis();
		boolean cartNearby = false;
		for (Seen s : seen) {
			if (now - s.time() <= MEMORY_MS && s.pos().distanceToSqr(center) <= 16.0) {
				cartNearby = true;
				break;
			}
		}
		LOGGER.info("[tntcartsound] explosion at {} - TNT minecart nearby: {}", center, cartNearby);
		if (!cartNearby) {
			return;
		}
		ClientLevel level = Minecraft.getInstance().level;
		if (level != null) {
			level.playLocalSound(center.x, center.y, center.z, SOUND, SoundSource.BLOCKS, 4.0F, 1.0F, false);
		}
	}
}package com.killsound;

import net.minecraft.client.Minecraft;
import net.minecraft.client.resources.sounds.SimpleSoundInstance;
import net.minecraft.resources.Identifier;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.world.entity.player.Player;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public final class KillTracker {
	private static final Logger LOGGER = LoggerFactory.getLogger("killsound");
	private static final SoundEvent SOUND = SoundEvent.createVariableRangeEvent(
			Identifier.fromNamespaceAndPath("killsound", "kill"));
	private static final long WINDOW_MS = 8000;

	private static Player lastTarget;
	private static long lastHitMillis;

	private KillTracker() {}

	public static void onAttack(Player target) {
		lastTarget = target;
		lastHitMillis = System.currentTimeMillis();
		LOGGER.info("[killsound] tracking hit on {}", target.getName().getString());
	}

	public static void tick() {
		if (lastTarget == null) {
			return;
		}
		if (System.currentTimeMillis() - lastHitMillis > WINDOW_MS) {
			lastTarget = null;
			return;
		}
		if (lastTarget.getHealth() <= 0.0F || lastTarget.isDeadOrDying()) {
			LOGGER.info("[killsound] {} died, playing sound", lastTarget.getName().getString());
			lastTarget = null;
			Minecraft.getInstance().getSoundManager().play(SimpleSoundInstance.forUI(SOUND, 1.0F, 1.0F));
		}
	}
}
