package com.nebula.myapp;

public final class AppUtils {
    private AppUtils() {}

    public static String formatLaunchStatus(int taps) {
        return "Interactive actions triggered: " + taps;
    }
}