#### Constructor calls `Ownable(msg.sender)

**Issue:** Constructor calls `Ownable(msg.sender)` (likely incorrect)  
**Risk:** May cause incorrect owner assignment; ownership controls compromised.  
**Fix:** Remove parameterized call; rely on OpenZeppelin Ownable default constructor.  
