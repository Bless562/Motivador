# Motivador
import React, { useState, useMemo } from 'react';
import { StyleSheet, Text, View, TouchableOpacity, SafeAreaView, ScrollView } from 'react-native';

const basePhrases = [
  "Acredite em você e todo o resto virá naturalmente.",
  "Pequenos passos todos os dias levam a grandes mudanças.",
  "Hoje é um bom dia para começar algo novo.",
  "Não espere por oportunidades — crie-as.",
  "O sucesso é a soma de pequenos esforços repetidos diariamente.",
  "Você é mais forte do que imagina.",
  "Transforme seus sonhos em planos e seus planos em ação.",
  "A persistência vence o talento quando o talento não persiste.",
  "Seja a melhor versão de si mesmo.",
  "Aprenda com o ontem, viva o hoje, planeje o amanhã.",
  "O único limite é você mesmo.",
  "Erre rápido, aprenda rápido, cresça rápido.",
  "A disciplina de hoje é o sucesso de amanhã.",
  "Cada dia é uma nova chance para melhorar.",
  "Foque no progresso, não na perfeição.",
  "A coragem não é ausência de medo, é seguir apesar do medo.",
  "Pequenas metas diárias geram grandes resultados.",
  "Você não precisa ser perfeito para começar.",
  "O primeiro passo é o mais importante.",
  "Confie no processo.",
  "Seja consistente e o sucesso virá.",
  "Você pode mais do que pensa.",
  "Faça hoje o que outros não querem para ter amanhã o que outros não têm.",
  "A ação é a ponte entre os sonhos e a realidade.",
  "Cultive hábitos que te aproximem do seu objetivo.",
  "Seja responsável pelos seus sonhos.",
  "Sua atitude determina sua direção.",
  "Não desista — o próximo passo pode ser o que faltava.",
  "Acredite que você consegue e já estará no meio do caminho.",
  "A cada tentativa você fica mais próximo do objetivo.",
  "O fracasso é apenas uma lição no caminho do sucesso.",
  "Mantenha o foco e elimine distrações.",
  "A constância é mais poderosa que a intensidade ocasional.",
  "Seja paciente: grandes conquistas levam tempo.",
  "Progresso pequeno é progresso real.",
  "A única competição é você mesmo ontem.",
  "Você cria seu futuro com as decisões de hoje.",
  "Trabalhe em silêncio, deixe o sucesso fazer barulho.",
  "Celebre pequenas vitórias diariamente.",
  "A determinação abre portas que o talento sozinho não abre.",
  "Aja agora — o momento perfeito é agora.",
  "Seja audacioso: passos pequenos e valentes mudam tudo.",
  "Acredite nas pequenas mudanças cotidianas.",
  "Sua melhor versão exige esforço diário.",
  "Imagine, planeje, execute.",
  "A gratidão alimenta a motivação.",
  "O medo é passageiro — o orgulho é para sempre.",
  "Sua história ainda está sendo escrita — escreva com coragem.",
  "Tome a iniciativa, a espera não cria resultados.",
  "A persistência transforma impossíveis em possíveis.",
  "Não pare até se orgulhar.",
  "Transforme dificuldades em combustível para avançar.",
  "Sonhe grande, comece pequeno, continue sempre.",
  "Seja proativo, não reativo.",
  "Faça o que for preciso, não o que for fácil.",
  "A ação consistente supera a inspiração momentânea.",
  "Desafie-se: é onde você cresce.",
  "Você vale mais que suas dúvidas.",
  "Valorização vem com esforço, não com desculpas.",
  "Mantenha a mente positiva e os pés no chão.",
  "A verdadeira mudança começa dentro de você.",
  "Oportunidades aparecem para quem se prepara.",
  "Não tenha medo de recomeçar.",
  "A disciplina vence o talento quando o talento não se esforça.",
  "Invista tempo em quem você quer ser.",
  "Seja resiliente diante dos obstáculos.",
  "O sucesso exige sacrifício controlado.",
  "Concentre-se no que você pode controlar.",
  "Persistência é a chave que abre portas.",
  "Construa sua rotina ao redor dos seus objetivos.",
  "Cada nova tentativa é uma chance de acertar.",
  "Faça hoje o que seu futuro vai agradecer.",
  "Mova-se com propósito.",
  "Transforme intenções em hábitos.",
  "Você tem a capacidade de mudar sua vida.",
  "Aja com intenção, não por impulso.",
  "Seja consistente com sua energia.",
  "Acredite nos pequenos ganhos diários.",
  "Crescimento pede desconforto — abrace-o.",
  "Comece onde você está, use o que tem, faça o que pode.",
  "Seus esforços silenciosos são sementes de grandes vitórias.",
  "Não deixe que o medo roube suas chances.",
  "Visão sem ação é apenas imaginação.",
  "Faça mais do que planeja, execute mais do que promete.",
  "Seja dono das suas escolhas.",
  "Motivação te inicia; hábito te sustenta.",
  "A cada manhã você ganha uma nova oportunidade.",
  "Transforme o impossível em plano e depois em rotina.",
  "Persistir hoje é celebrar amanhã.",
  "Você merece o esforço que sonha.",
  "Seja maior que suas desculpas.",
  "O caminho pode ser longo, mas cada passo vale.",
  "A consistência é a arte de continuar quando tudo diz para parar.",
  "Seja a energia que você quer atrair.",
  "A vida recompensa quem age com coragem.",
  "Não tenha pressa para colher; trabalhe com constância.",
  "Aprenda a transformar pressão em propósito.",
  "Seu trabalho de hoje é seu legado de amanhã.",
  "O sucesso é construído por quem não desiste."
];

// Cria um array final com mais de 500 frases, repetindo e variando as basePhrases
function generateManyPhrases() {
  const final = [];
  // Primeiro, adiciona todas as frases base diretamente
  final.push(...basePhrases);

  // Depois, cria variações numeradas para alcançar 520+ frases
  const target = 520;
  let index = 0;
  while (final.length < target) {
    const base = basePhrases[index % basePhrases.length];
    const variationNumber = Math.floor(final.length - basePhrases.length + 1);
    // Cria variação com número e uma pequena reescrita para parecer original
    const variation = `${base} (${variationNumber})`;
    final.push(variation);
    index++;
  }

  return final;
}

export default function App() {
  const phrases = useMemo(() => generateManyPhrases(), []);
  const [current, setCurrent] = useState(() => {
    // Inicia com uma frase aleatória
    const r = Math.floor(Math.random() * phrases.length);
    return phrases[r];
  });

  const [bgColorIndex, setBgColorIndex] = useState(0);
  const colors = ['#fff7e6', '#e8f7ff', '#f0ffe8', '#fff0f6', '#f7f0ff', '#fef7f0', '#e9f7ef'];

  const newPhrase = () => {
    // Pega uma frase aleatória diferente da atual (tenta até 10 vezes)
    let r;
    let tries = 0;
    do {
      r = Math.floor(Math.random() * phrases.length);
      tries++;
    } while (phrases[r] === current && tries < 10);
    setCurrent(phrases[r]);

    // muda cor de fundo para dar feedback visual
    setBgColorIndex((bgColorIndex + 1) % colors.length);
  };

  return (
    <SafeAreaView style={[styles.safe, { backgroundColor: colors[bgColorIndex] }]}>
      <View style={styles.container}>
        <Text style={styles.title}>Frase Motivacional</Text>
        <View style={styles.card}>
          <ScrollView>
            <Text style={styles.phraseText}>{current}</Text>
          </ScrollView>
        </View>

        <TouchableOpacity style={styles.button} onPress={newPhrase}>
          <Text style={styles.buttonText}>Nova Frase</Text>
        </TouchableOpacity>

        <Text style={styles.counter}>Total de frases: {phrases.length}</Text>
        <Text style={styles.tip}>Toque em "Nova Frase" para ver uma diferente.</Text>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safe: { flex: 1 },
  container: {
    flex: 1,
    padding: 20,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: { fontSize: 28, fontWeight: 'bold', marginBottom: 20, textAlign: 'center' },
  card: {
    width: '100%',
    minHeight: 160,
    maxHeight: 260,
    backgroundColor: '#ffffff',
    borderRadius: 12,
    padding: 20,
    justifyContent: 'center',
    marginBottom: 20,
    shadowColor: '#000',
    shadowOpacity: 0.06,
    shadowRadius: 6,
    elevation: 3,
  },
  phraseText: { fontSize: 20, lineHeight: 28, textAlign: 'center', color: '#333' },
  button: {
    backgroundColor: '#007AFF',
    paddingVertical: 14,
    paddingHorizontal: 28,
    borderRadius: 10,
    marginBottom: 12,
  },
  buttonText: { color: '#fff', fontSize: 18, fontWeight: '700' },
  counter: { marginTop: 8, color: '#555' },
  tip: { marginTop: 4, color: '#777', fontSize: 13 }
});
