Welcome to the TRMemoryWave wiki!
You can use TRMemoryWave
like this:  
- (void)applicationDidBecomeActive:(UIApplication *)application {
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        [CHDMemoryWave show];
    });
}