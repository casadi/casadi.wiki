The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
 Here's the log file for step 'all': 
```
[  0%] Building CXX object symbolic/CMakeFiles/casadi.dir/options_functionality.o
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:39:1: error: expected ‘{’ before ‘double’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:42:3: error: expected initializer before ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:43:11: error: ‘b’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:45:17: error: ‘m’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:47:3: error: expected unqualified-id before ‘for’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:47:16: error: ‘i’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:47:22: error: expected unqualified-id before ‘++’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:50:3: error: expected unqualified-id before ‘for’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:50:16: error: ‘j’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:50:22: error: expected unqualified-id before ‘++’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:56:3: error: expected unqualified-id before ‘for’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:56:16: error: ‘j’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:56:22: error: ‘j’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:71:3: error: expected unqualified-id before ‘return’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:80:8: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘double getBestMatches(const string&, const std::vector<std::basic_string<char> >&, std::vector<std::basic_string<char> >&, int)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:87:59: error: ‘wordDistance’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:104:8: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:104:125: error: non-member function ‘double getBestMatches(const string&, std::vector<std::basic_string<char> >&, int)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘double getBestMatches(const string&, std::vector<std::basic_string<char> >&, int)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:20: error: ‘opt_type’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:20: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:8: note:   ‘CasADi::opt_type’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:28: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:28: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:46: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:46: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:46: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:49: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:98: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:99: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:109:103: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:118:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:118:68: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:118:81: error: ISO C++ forbids declaration of ‘op’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void setOption(const string&, const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:119:21: error: ‘assert_exists’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:122:10: error: request for member ‘isEmptyVector’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:123:5: error: ‘dictionary_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:123:25: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:123:48: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:128:11: error: request for member ‘can_cast_to’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:128:23: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:130:52: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:131:12: error: request for member ‘getType’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:131:25: error: ‘OT_BOOLEAN’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:131:25: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:19: note:   ‘CasADi::OT_BOOLEAN’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:133:34: error: ‘OT_REAL’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:133:34: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:43: note:   ‘CasADi::OT_REAL’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:133:68: error: ‘OT_INTEGER’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:133:68: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:31: note:   ‘CasADi::OT_INTEGER’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:137:43: error: request for member ‘get_description’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:139:10: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:24: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:24: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:35: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:35: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:53: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:53: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:53: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:113: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:114: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:141:118: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:150:8: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:152:5: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:152:5: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:152:17: error: expected ‘;’ before ‘problem’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:153:12: error: request for member ‘isStringVector’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:154:49: error: request for member ‘toStringVector’ in ‘op’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:157:10: error: ‘problem’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:24: error: the value of ‘GenericType’ is not usable in a constant expression
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:152:5: note: ‘GenericType’ was not declared ‘constexpr’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:35: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:35: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:53: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:53: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:53: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:113: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:114: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:163:118: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:170:59: error: ‘problem’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:24: error: the value of ‘GenericType’ is not usable in a constant expression
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:152:5: note: ‘GenericType’ was not declared ‘constexpr’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:35: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:35: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:53: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:53: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:53: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:113: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:114: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:172:118: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:180:3: error: ‘dictionary_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:182:1: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:186:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:186:71: error: non-member function ‘void assert_exists(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void assert_exists(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:188:15: error: ‘opt_type’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:188:15: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:8: note:   ‘CasADi::opt_type’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:188:23: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:188:23: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:188:41: error: expected initializer before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:189:6: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:189:12: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:197:36: error: ‘printOption’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:203:1: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:230:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:230:68: error: ‘opt_type’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:230:78: error: ISO C++ forbids declaration of ‘type’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:230:90: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:230:103: error: ISO C++ forbids declaration of ‘def_val’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void addOption(const string&, const int&, const int&, const string&, const string&, bool)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:232:15: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:232:15: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:232:26: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:232:26: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:232:44: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:237:42: error: request for member ‘push_back’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:240:22: error: request for member ‘push_back’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:243:60: error: invalid conversion from ‘int’ to ‘const char*’ [-fpermissive]
/usr/include/c++/4.6/bits/basic_string.h:485:7: error:   initializing argument 1 of ‘std::basic_string<_CharT, _Traits, _Alloc>::basic_string(const _CharT*, const _Alloc&) [with _CharT = char, _Traits = std::char_traits<char>, _Alloc = std::allocator<char>]’ [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:68: error: ‘opt_type’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:78: error: ISO C++ forbids declaration of ‘type’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:90: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:103: error: ISO C++ forbids declaration of ‘def_val’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:150: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:150: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:161: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:248:161: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void addOption(const string&, const int&, const int&, const string&, const int&, bool)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:251:18: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:252:6: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:252:6: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:259:3: error: ‘defaults_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:260:3: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:262:15: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:262:15: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:262:26: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:262:26: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:262:44: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:265:18: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:266:22: error: request for member ‘insert’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:266:47: error: request for member ‘end’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:269:20: error: request for member ‘insert’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:269:45: error: request for member ‘end’ in ‘allowed_vals_vec’, which is of non-class type ‘int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:269:65: error: request for member ‘begin’ in ‘allowed_vals’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:269:87: error: request for member ‘end’ in ‘allowed_vals’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:271:15: error: request for member ‘isNull’ in ‘def_val’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:272:5: error: ‘dictionary_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:276:18: error: ‘description_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:283:3: error: ‘description_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:285:3: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:289:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:289:86: error: non-member function ‘void printOption(const string&, std::ostream&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void printOption(const string&, std::ostream&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:290:20: error: ‘opt_type’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:290:20: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:8: note:   ‘CasADi::opt_type’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:290:28: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:290:28: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:290:46: error: expected initializer before ‘allowed_option_it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:291:8: error: ‘allowed_option_it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:291:27: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:294:54: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:297:7: error: ‘Dictionary’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:297:34: error: expected ‘;’ before ‘dictionary_it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:298:10: error: ‘dictionary_it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:298:25: error: ‘dictionary_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:305:68: error: ‘description_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:36: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:36: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:47: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:47: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:49: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:49: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:67: error: expected initializer before ‘allowed_it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:313:11: error: ‘allowed_it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:313:23: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:314:27: error: the value of ‘GenericType’ is not usable in a constant expression
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:36: note: ‘GenericType’ was not declared ‘constexpr’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:314:38: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:314:38: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:314:50: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:315:21: error: request for member ‘size’ in ‘allowed’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:28: error: the value of ‘GenericType’ is not usable in a constant expression
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:312:36: note: ‘GenericType’ was not declared ‘constexpr’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:39: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:39: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:57: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:57: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:57: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:68: error: request for member ‘begin’ in ‘allowed’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:88: error: request for member ‘end’ in ‘allowed’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:93: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:94: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:317:98: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:328:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:328:62: error: non-member function ‘void printOptions(std::ostream&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void printOptions(std::ostream&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:19: error: ‘opt_type’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:19: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:8: note:   ‘CasADi::opt_type’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:27: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:27: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:45: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:45: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:45: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:48: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:98: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:102: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:330:104: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:336:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:336:61: error: non-member function ‘bool hasOption(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘bool hasOption(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:337:10: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:340:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:340:64: error: non-member function ‘bool hasSetOption(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘bool hasSetOption(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:342:3: error: ‘Dictionary’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:342:30: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:343:10: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:343:16: error: ‘dictionary_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:347:1: error: ‘OptionsFunctionality’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:350:1: error: ‘OptionsFunctionality’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:353:1: error: ‘OptionsFunctionalityNode’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:357:7: error: ‘OptionsFunctionalityNode’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:361:1: error: ‘OptionsFunctionalityNode’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:365:1: error: ‘OptionsFunctionalityNode’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:368:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:368:63: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:368:76: error: ISO C++ forbids declaration of ‘op’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void setOption(const string&, const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:368:6: error: redefinition of ‘void setOption(const string&, const int&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:118:6: error: ‘void setOption(const string&, const int&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:369:5: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:372:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:372:44: error: ‘Dictionary’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:372:56: error: ISO C++ forbids declaration of ‘dict’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void setOption(const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:373:5: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:376:26: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:376:65: error: non-member function ‘std::vector<std::basic_string<char> > getOptionNames()’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::vector<std::basic_string<char> > getOptionNames()’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:377:11: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:380:13: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:380:80: error: non-member function ‘std::string getOptionDescription(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::string getOptionDescription(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:381:11: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:385:1: error: ‘opt_type’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:390:13: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:390:77: error: non-member function ‘std::string getOptionTypeName(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::string getOptionTypeName(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:391:11: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:13: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:13: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:24: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:24: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:26: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:89: error: non-member function ‘int getOptionAllowed(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘int getOptionAllowed(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:396:11: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:399:1: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:403:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:403:57: error: non-member function ‘bool hasOption(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘bool hasOption(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:403:6: error: redefinition of ‘bool hasOption(const string&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:336:6: error: ‘bool hasOption(const string&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:404:12: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:407:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:407:60: error: non-member function ‘bool hasSetOption(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘bool hasSetOption(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:407:6: error: redefinition of ‘bool hasSetOption(const string&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:340:6: error: ‘bool hasSetOption(const string&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:408:12: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:411:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:411:58: error: non-member function ‘void printOptions(std::ostream&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void printOptions(std::ostream&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:411:6: error: redefinition of ‘void printOptions(std::ostream&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:328:6: error: ‘void printOptions(std::ostream&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:412:5: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:415:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:415:40: error: non-member function ‘bool checkNode()’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘bool checkNode()’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:29: error: ISO C++ forbids declaration of ‘type name’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:29: error: expected ‘>’ before ‘OptionsFunctionalityNode’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:29: error: expected ‘(’ before ‘OptionsFunctionalityNode’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:29: error: ‘OptionsFunctionalityNode’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:29: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.hpp:133:7: note:   ‘CasADi::OptionsFunctionalityNode’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:54: error: expected primary-expression before ‘>’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:60: error: no matching function for call to ‘get()’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:60: note: candidates are:
/usr/include/c++/4.6/utility:133:36: note: template<long unsigned int _Int, class _Tp1, class _Tp2> typename std::tuple_element<_Int, std::pair<_Tp1, _Tp2> >::type& std::get(std::pair<_Tp1, _Tp2>&)
/usr/include/c++/4.6/utility:138:42: note: template<long unsigned int _Int, class _Tp1, class _Tp2> const typename std::tuple_element<_Int, std::pair<_Tp1, _Tp2> >::type& std::get(const std::pair<_Tp1, _Tp2>&)
/usr/include/c++/4.6/tuple:531:33: note: template<long unsigned int __i, class ... _Elements> typename std::__add_ref<typename std::tuple_element<__i, std::tuple<_Elements ...> >::type>::type std::get(std::tuple<_Elements ...>&)
/usr/include/c++/4.6/tuple:538:39: note: template<long unsigned int __i, class ... _Elements> typename std::__add_c_ref<typename std::tuple_element<__i, std::tuple<_Elements ...> >::type>::type std::get(const std::tuple<_Elements ...>&)
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:416:65: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:419:6: error: ‘OptionsFunctionality’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:419:46: error: ‘OptionsFunctionality’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:419:68: error: ISO C++ forbids declaration of ‘obj’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void copyOptions(const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:420:5: error: invalid use of ‘this’ in non-member function
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:423:7: error: ‘Dictionary’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:427:7: error: ‘Dictionary’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:431:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:431:48: error: ‘Dictionary’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:431:60: error: ISO C++ forbids declaration of ‘dict’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void setOption(const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:431:6: error: redefinition of ‘void setOption(const int&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:372:6: error: ‘void setOption(const int&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:432:7: error: ‘Dictionary’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:432:34: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:432:51: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:432:60: error: request for member ‘end’ in ‘dict’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:437:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:437:50: error: ‘OptionsFunctionality’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:437:72: error: ISO C++ forbids declaration of ‘obj’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void copyOptions(const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:437:6: error: redefinition of ‘void copyOptions(const int&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:419:6: error: ‘void copyOptions(const int&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:438:17: error: request for member ‘dictionary’ in ‘obj’, which is of non-class type ‘const int’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:441:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:441:54: error: non-member function ‘void repr(std::ostream&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void repr(std::ostream&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:442:29: error: ‘getOption’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:445:26: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:445:69: error: non-member function ‘std::vector<std::basic_string<char> > getOptionNames()’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::vector<std::basic_string<char> > getOptionNames()’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:445:26: error: redefinition of ‘std::vector<std::basic_string<char> > getOptionNames()’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:376:26: error: ‘std::vector<std::basic_string<char> > getOptionNames()’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:19: error: ‘opt_type’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:19: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:34:8: note:   ‘CasADi::opt_type’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:27: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:27: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:45: error: invalid type in declaration before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:45: error: expected ‘;’ before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:45: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:48: error: ‘allowed_options’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:98: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:102: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:447:104: error: expected ‘;’ before ‘)’ token
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:454:13: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:454:85: error: non-member function ‘std::string getOptionDescription(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::string getOptionDescription(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:454:13: error: redefinition of ‘std::string getOptionDescription(const string&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:380:13: error: ‘std::string getOptionDescription(const string&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:456:44: error: ‘description_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:461:1: error: ‘opt_type’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:469:1: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:476:13: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:476:82: error: non-member function ‘std::string getOptionTypeName(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘std::string getOptionTypeName(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:476:13: error: redefinition of ‘std::string getOptionTypeName(const string&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:390:13: error: ‘std::string getOptionTypeName(const string&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:477:10: error: ‘GenericType’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:477:62: error: ‘getOptionType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:13: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:13: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:24: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:24: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:26: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:94: error: non-member function ‘int getOptionAllowed(const string&)’ cannot have cv-qualifier
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘int getOptionAllowed(const string&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:480:26: error: redefinition of ‘int getOptionAllowed(const string&)’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:395:26: error: ‘int getOptionAllowed(const string&)’ previously defined here
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:27: error: ‘GenericType’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:27: note: suggested alternative:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/generic_type.hpp:40:9: note:   ‘CasADi::GenericType’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:38: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:38: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:40: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:40: error: template argument 4 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:58: error: expected initializer before ‘it’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:483:7: error: ‘it’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:483:11: error: ‘allowed_vals_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:484:22: error: the value of ‘GenericType’ is not usable in a constant expression
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:482:27: note: ‘GenericType’ was not declared ‘constexpr’
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:484:33: error: template argument 1 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:484:33: error: template argument 2 is invalid
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:487:6: error: ‘OptionsFunctionalityNode’ has not been declared
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:487:74: error: ‘GenericType’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:487:87: error: ISO C++ forbids declaration of ‘def_val’ with no type [-fpermissive]
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: In function ‘void setDefault(const string&, const int&)’:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:489:3: error: ‘defaults_’ was not declared in this scope
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp: At global scope:
/home/casadibot/slaves/trunktesterbot/full/source/symbolic/options_functionality.cpp:493:1: error: expected declaration before ‘}’ token
make[2]: *** [symbolic/CMakeFiles/casadi.dir/options_functionality.o] Error 1
make[1]: *** [symbolic/CMakeFiles/casadi.dir/all] Error 2
make: *** [all] Error 2

```
